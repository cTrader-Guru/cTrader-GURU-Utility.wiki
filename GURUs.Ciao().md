Semplice funzione dimostrativa per principianti, esprime il concetto di metodo statico : 

```
using System;  
using cAlgo.API;  
using cTrader_GURU;  
  
namespace cAlgo.Robots  
{  

    [Robot(TimeZone = TimeZones.UTC, AccessRights = AccessRights.None)]  
    public class TestDLL : Robot  
    {  
      
	    protected override void OnStart()  
	    {  
	      
		    Print(GURUs.Ciao());	

		    // --> Hello Worlds !

		    Stop();		      

	    }        

    }    

}
```
