## Requirements
- Unity `2021.3.5f1` installed (If you're using the Unity Hub, you can go to: `unityhub://2021.3.5f1/40eb3a945986` in a browser to easily install the correct version)
- Windows Build Support (IL2CPP) and the Android Build Support modules (both the SDK/NDK and OpenJDK) for Unity

## Project Setup
1. Create a new 3D (URP) project from the Unity Hub
2. Open the package manager (Window -> Package Manager)
3. Add the following packages from git:
- https://github.com/StressLevelZero/Custom-RenderPipelineCore.git
- https://github.com/StressLevelZero/Custom-URP.git#Bonelab
- https://github.com/HENRYMARTIN5/OpenMarrow.git
4. Once installed, select `Stress Level Zero → Void Tools → Validate Project Settings`, then `Fix All`.