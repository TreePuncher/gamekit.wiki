Root Signature DeferredPass::FillRTRig: 

    - 0. (DFRP_CameraConstants)    Constant Buffer View - All    
    - 1. (DFRP_ShadingConstants)   Constant Buffer View - All 
    - 2. (DFRP_TextureConstants)   Constant Buffer View - All
    - 3. (DFRP_AnimationResources) Constant Buffer View - Vertex Shader Only
    - 4. (DFRP_Textures)           Shader Resource View - Pixel Shader Only
    Users: DoDeferredPass


Root Signature DeferredPass::ShadingRTSig: 

    - 0. (DSRP_DescriptorTable)    Descriptor Table - All
        + 0 - 5. (unnamed) Shader Resource View     - All
        + 6.     (unnamed) Unordered Access View    - All
        + 7 - 8. (unnamed) Constant Buffer View     - All
    Users: ShadeDeferredPass

Root Signature RS2UAVs4SRVs4CBs: 

    - 0. (unnamed) Descriptor Table - All 
        + 0 - 3. (unnamed) Shader Resource View - All 
        + 4 - 7. (unnamed) Constant Buffer View - All 
    - 1. (unnamed) Constant Buffer View - All  
    - 2. (unnamed) Constant Buffer View - All 
    - 3. (unnamed) Constant Buffer View - All 
    
    Users: Shadow Map Pass, DrawGUI

Root Signature RS4CBVs4SRVs

    - 0. (unnamed) Descriptor Table - All 
        + 0 - 3. (unnamed) Shader Resource View - All 
        + 4 - 7. (unnamed) Constant Buffer View - All 
    - 1. (unnamed) Constant Buffer View  - All     
    - 2. (unnamed) Constant Buffer View  - All 
    - 3. (unnamed) Constant Buffer View  - All 
    - 4. (unnamed) Unordered Access View - All 

Root Signature RS4CBVs_SO

    Stream Out Enabled, Thought I needed this one, but never did, may be removed
    - 0. (unnamed) Descriptor Table - All 
        + 0 - 1.  (unnamed) Unordered Access Views - All 
        + 4 - 7.  (unnamed) Shader Resource Views  - All 
        + 8 - 11. (unnamed) Constant Buffer Views - All 
    - 1. (unnamed) Constant Buffer View - All    
    - 2. (unnamed) Constant Buffer View - All 
    - 3. (unnamed) Constant Buffer View - All 
    - 4. (unnamed) Constant Buffer View - All  
    