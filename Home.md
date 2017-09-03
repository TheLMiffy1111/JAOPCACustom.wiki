## Indroduction
JAOPCACustom is a addon to JAOPCA that enables modpack devs to add their own materials to JAOPCA. The mod contains only one JSON config file and the mod generates all materials from it.  
## JSON Specification
Go here:  
https://gist.github.com/TheLMiffy1111/cf309b18d016cb5c7feb07864ab7b098  
Example:  
https://gist.github.com/TheLMiffy1111/83f91174b8069d5b1c01cb28e82fa5e1
## Where assets go
Note: Usage with Resource Loader is highly recommended!  
Every emtry created by this mod will search for assets with their name in jaopca's resource domain.    
Item models will go to jaopca/models/item.  
Blockstate files will go to jaopca/blockstates.  
Fluid blockstate files will go to jaopca/blockstates/fluids.  
Create every other file as if one were making a resourcepack.