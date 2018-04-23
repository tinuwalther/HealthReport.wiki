# Pester
Test Scripts and Infrastructure with Pester.  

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
    write-host "Function Get-ServiceState: $($ret.Name) = $($ret.State)"
    return $ret.State

}

Describe "Mock specified service state" {

    $ServiceName = 'Netlogon'

    It "$ServiceName returns Running" {
        Mock Get-ServiceState -Name $ServiceName { 'Running' }
	    Get-ServiceState -Name $ServiceName | Should be 'Running'
	}

    It "$ServiceName returns Stopped" {
        Mock Get-ServiceState -Name $ServiceName { 'Stopped' }
	    Get-ServiceState -Name $ServiceName  | Should be 'Stopped'
	}

}
````
### Output
````
Describing Mock specified service state
 [+] Netlogon returns Running 1.5s
 [+] Netlogon returns Stopped 252ms
````