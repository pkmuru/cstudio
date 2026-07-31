<#
.SYNOPSIS
    Read-only diagnostic. Tells you exactly why the "Connect to continue" card
    is failing for your users. Changes nothing.

.EXAMPLE
    .\verify-grant.ps1 -ConnectorAppId "<guid>" -ApiAppId "<guid>"
#>

[CmdletBinding()]
param(
    [Parameter(Mandatory = $true)][string]$ConnectorAppId,
    [Parameter(Mandatory = $true)][string]$ApiAppId
)

$ErrorActionPreference = 'Stop'

Connect-MgGraph -Scopes 'Application.Read.All', 'DelegatedPermissionGrant.ReadWrite.All' | Out-Null

Write-Host ''
Write-Host '=== Connection diagnostic ===' -ForegroundColor Cyan
Write-Host ''

$problems = @()

# --- 1. Connector service principal ------------------------------------------
$sp = Get-MgServicePrincipal -Filter "appId eq '$ConnectorAppId'" -ErrorAction SilentlyContinue
if (-not $sp) {
    Write-Host '[FAIL] Connector service principal MISSING' -ForegroundColor Red
    $problems += 'Run grant-consent.ps1 - the connector SP does not exist in this tenant.'
}
else {
    Write-Host ("[ OK ] Connector SP    : {0}" -f $sp.DisplayName) -ForegroundColor Green
}

# --- 2. API service principal ------------------------------------------------
$api = Get-MgServicePrincipal -Filter "appId eq '$ApiAppId'" -ErrorAction SilentlyContinue
if (-not $api) {
    Write-Host '[FAIL] API service principal MISSING' -ForegroundColor Red
    $problems += 'Your API has an app registration but no enterprise application in this tenant.'
}
else {
    Write-Host ("[ OK ] API SP          : {0}" -f $api.DisplayName) -ForegroundColor Green
    Write-Host ("       App ID URI      : {0}" -f ($api.IdentifierUris -join ', '))
    Write-Host ("       Exposed scopes  : {0}" -f (($api.Oauth2PermissionScopes | Select-Object -ExpandProperty Value) -join ', '))

    # --- 3. Assignment required ---------------------------------------------
    if ($api.AppRoleAssignmentRequired) {
        Write-Host '[WARN] Assignment required = Yes' -ForegroundColor Yellow
        Write-Host '       Users not assigned to this app get AADSTS50105.' -ForegroundColor Yellow
        $problems += 'Assign your agent users (or a security group) to the API enterprise app, or set Assignment required = No.'
    }
    else {
        Write-Host '[ OK ] Assignment required = No' -ForegroundColor Green
    }
}

# --- 4. The grant itself -----------------------------------------------------
if ($sp -and $api) {
    Write-Host ''
    $grants = Get-MgOauth2PermissionGrant -Filter "clientId eq '$($sp.Id)'" |
              Where-Object { $_.ResourceId -eq $api.Id }

    if (-not $grants) {
        Write-Host '[FAIL] NO GRANT between the connector and your API' -ForegroundColor Red
        $problems += 'Run grant-consent.ps1. This is the most common cause.'
    }
    foreach ($g in $grants) {
        if ($g.ConsentType -eq 'AllPrincipals') {
            Write-Host ('[ OK ] AllPrincipals grant. Scope: {0}' -f $g.Scope) -ForegroundColor Green
        }
        else {
            Write-Host ('[FAIL] Per-user grant only (PrincipalId {0})' -f $g.PrincipalId) -ForegroundColor Red
            Write-Host '       THIS is why it works for you and fails for everyone else.' -ForegroundColor Red
            $problems += 'Delete the Principal grant and recreate as AllPrincipals - run grant-consent.ps1.'
        }
    }
}

# --- Summary -----------------------------------------------------------------
Write-Host ''
Write-Host '--- Summary ---' -ForegroundColor Cyan
if ($problems.Count -eq 0) {
    Write-Host 'Entra configuration looks correct.' -ForegroundColor Green
    Write-Host ''
    Write-Host 'If users still fail, the cause is downstream of Entra. Check:'
    Write-Host '  * Application ID URI on the connection matches EXACTLY'
    Write-Host '    (api://guid and api://guid/ are different resources)'
    Write-Host '  * Users have access to the Power Platform environment'
    Write-Host '  * Conditional Access is not blocking the connector app'
    Write-Host '  * Entra sign-in logs -> filter to the connector app -> read the AADSTS code'
}
else {
    foreach ($p in $problems) { Write-Host ("  -> {0}" -f $p) -ForegroundColor Yellow }
}
Write-Host ''
