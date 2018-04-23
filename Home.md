## Mock
````
function Get-SpecifiedService{
    [CmdletBinding()]
    param(
        $Name
    )
    $ret = Get-WmiObject -Class win32_service -Filter "name='$Name'" -ErrorAction SilentlyContinue
    return $ret.State

}

Describe "Get Windows specified service" {

    $result = Get-SpecifiedService -Name 'Netlogon'

    Context "Mock with should be running" {
        
        Mock Get-SpecifiedService {return 'Running'}

        It "wuauserv returns $result" {
	        $result | Should be 'Running'
	    }
    }

    Context "Mock with should be stopped" {
        
        Mock Get-SpecifiedService {return 'Stopped'}

        It "wuauserv returns $result" {
	        $result | Should be 'Stopped'
	    }
    }

}
````