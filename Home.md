## Mock
````
function Get-ServiceState{
    [CmdletBinding()]
    param(
        $Name
    )
    $ret = Get-WmiObject -Class win32_service -Filter "name='$Name'" -ErrorAction SilentlyContinue
    write-host "Function Get-ServiceState: $($ret.Name) = $($ret.State)"
    return $ret.State

}

Describe "Mock specified service state" {

    $ServiceName = 'Netlogon'
    $result = Get-ServiceState -Name $ServiceName

    Context "Mock with 'should be running'" {
        
        Mock Get-SpecifiedService {return 'Running'}

        It "$ServiceName returns $result" {
	        $result | Should be 'Running'
	    }
    }

    Context "Mock with 'should be stopped'" {
        
        Mock Get-SpecifiedService {return 'Stopped'}

        It "$ServiceName returns $result" {
	        $result | Should be 'Stopped'
	    }
    }

}
````