# Pester
Test Scripts and Infrastructure with Pester.  

## Installation
https://www.powershellgallery.com/packages/Pester    
Install-Module -Name Pester -RequiredVersion 4.3.1 -Force -SkipPublisherCheck    

## Using New-Fixture
New-Fixture is a cmdlet that is shipped within the pester module. It allows us to pre-create an empty script together with an empty test file. It is the fastest way to get you started from scratch.    

To create our first PowerShell pester test, it is as easy as calling New-Fixture like this:   
`New-Fixture -Path C:\Scripting\Function -Name Scriptname`

## Mock
Mocks the behavior of an existing command with an alternate implementation.   

### Code
````
function Get-ServiceState{
    [CmdletBinding()]
    param(
        $Name
    )
    $ret = Get-WmiObject -Class win32_service -Filter "name='$Name'"
    Write-Verbose "Function Get-ServiceState: $($ret.Name) = $($ret.State)" -Verbose
    return $ret.State

}


Describe "Mock specified service state" {

    $ServiceName = 'Netlogon'
    # Calls the function real
    Get-ServiceState -Name $ServiceName

    It "$ServiceName returns Running" {
        # Fake the function with the return 'Running'
        Mock Get-ServiceState -Name $ServiceName { 'Running' }
	    Get-ServiceState -Name $ServiceName | Should be 'Running'
	}

    It "$ServiceName returns Stopped" {
        # Fake the function with the return 'Stopped'
        Mock Get-ServiceState -Name $ServiceName { 'Stopped' }
	    Get-ServiceState -Name $ServiceName | Should be 'Stopped'
	}

}
````
### Output
````
Describing Mock specified service state
VERBOSE: Function Get-ServiceState: Netlogon = Stopped
 [+] Netlogon returns Running 333ms
 [+] Netlogon returns Stopped 24ms
````