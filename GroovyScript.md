1. Add required stage for dimension, with option to allow bypass keys
(By default it won't allow bypass keys)
- `quaternary.brokenwings.compat.gamestages.GameStagesCompat#addDimensionRestriction(java.lang.String, int)`  
(stage, dimensionId)
- `quaternary.brokenwings.compat.gamestages.GameStagesCompat#addDimensionRestriction(java.lang.String, int, boolean)`  
(stage, dimensionId, allowBypassKeys)  

2. Add global stage to allow player fly in non-blacklisted dimension
- `quaternary.brokenwings.compat.gamestages.GameStagesCompat#addGlobalAllowStage(java.lang.String)`  
(stage)
