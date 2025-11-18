# HoloHuman XR - UE5 Implementation Guide

**Project:** Transition from Unity to Unreal Engine 5 + Full-Body Expansion
**Status:** Phase 1 - Heart System Implementation
**Target Platform:** Meta Quest 2
**Timeline:** 9 weeks for Phase 1

---

## 📁 Project Overview

### Current Assets (Already Complete)
- ✅ **Backend:** Python/Flask REST API (7 endpoints)
  - Location: `Backend/ecg_api.py` and related modules
  - Endpoints: ECG analysis, heart rate detection, region mapping, LLM interpretation
  - Documentation: `Backend/API_INTEGRATION_GUIDE.md`
- ✅ **Sample Data:** `Backend/dummy_data/*.json` (ECG test files)
- ✅ **Documentation:** Comprehensive API docs and setup guides

### What You're Building (Phase 1)
- 🎯 **UE5 VR Application** for Meta Quest 2
- 🎯 **3D Heart Visualization** with 10 anatomical regions
- 🎯 **Real-time ECG Data Integration** via REST API
- 🎯 **Interactive VR Experience** (grab, rotate, select regions)

---

## 🚀 Week-by-Week Implementation Plan

### **WEEK 1: UE5 Setup & Environment**

#### Day 1-2: Install Unreal Engine 5

**Step 1: Download Epic Games Launcher**
```
1. Go to: https://www.unrealengine.com/download
2. Download Epic Games Launcher
3. Install and create Epic Games account
4. Open Launcher → Library → Engine Versions
5. Click "+" to add engine version
6. Select: Unreal Engine 5.4 (latest stable)
7. Click "Install" (download size: ~40 GB, install time: 30-60 min)
```

**Step 2: Create New VR Project**
```
1. Open Epic Games Launcher → Library → Launch UE 5.4
2. Create New Project:
   - Template: Games → Virtual Reality
   - Project Name: HoloHumanXR
   - Location: C:/Projects/HoloHumanXR (or your preferred path)
   - Blueprint or C++: Blueprint (recommended for faster prototyping)
   - Target Platform: Mobile
   - Quality Preset: Scalable
   - Starter Content: No (keeps project smaller)
   - Raytracing: Disabled (Quest 2 doesn't support it)
3. Click "Create"
4. Wait for project to initialize (~5-10 minutes first time)
```

**Step 3: Configure for Quest 2**
```
1. In UE5 Editor → Edit → Plugins
2. Search "Meta XR" → Enable "Meta XR" plugin
3. Restart UE5 Editor
4. Edit → Project Settings → Platforms → Android:
   - Minimum SDK Version: 29
   - Target SDK Version: 32
   - Package for Oculus Mobile: Quest 2
   - Support Vulkan: True
5. Edit → Project Settings → Engine → Rendering:
   - Mobile HDR: False
   - Mobile MSAA: 2x
   - Forward Shading: True (better VR performance)
```

**Step 4: Test VR Template**
```
1. Connect Quest 2 to PC via USB-C cable
2. Enable Developer Mode on Quest 2:
   - Open Oculus app on phone
   - Go to Settings → Developer Mode → Enable
3. In UE5: File → Package Project → Android → Android (ASTC)
4. Select output folder: HoloHumanXR_Build
5. Wait for build (~10-20 minutes first time)
6. Install APK to Quest 2:
   - Open command prompt
   - Navigate to build folder
   - Run: adb install HoloHumanXR.apk
7. Put on Quest 2, launch app from Unknown Sources
8. Test: Can you see VR environment? Controllers working?
```

#### Day 3-4: Install VaRest Plugin

**Step 1: Download VaRest from Marketplace**
```
1. In UE5 Editor → Edit → Plugins
2. Search "VaRest" in Marketplace tab
3. Click "Install to Engine" (it's free)
4. Wait for download (~50 MB)
5. Restart UE5 Editor
6. Verify: Edit → Plugins → Installed → VaRest (should show as enabled)
```

**Step 2: Test REST API Connection**
```
1. Ensure your Python backend is running:
   - Open terminal in Backend/ folder
   - Run: python ecg_api.py
   - Should see: "Backend ready!" and "Running on http://localhost:5000"

2. Create test Blueprint in UE5:
   - Content Browser → Right-click → Blueprint Class → Actor
   - Name: BP_APITest
   - Open BP_APITest
   - Event Graph:
     - Add Event BeginPlay node
     - Add "Construct JSON Request" node (VaRest)
     - Set URL: http://localhost:5000/health
     - Set Verb: GET
     - Connect to "Process Request" node
     - Bind "On Response Received" event
     - Print response to Output Log
   - Save and compile

3. Test:
   - Drag BP_APITest into level
   - Click Play (PIE - Play In Editor)
   - Check Output Log (Window → Output Log)
   - Should see: {"status": "healthy", "model_loaded": true}
```

**Expected Output:**
```
LogTemp: Response received: {"status":"healthy","model_loaded":true,"simulation_mode":false}
```

#### Day 5-7: Project Structure Setup

**Create Folder Organization:**
```
Content/
├── Core/
│   ├── Blueprints/
│   │   ├── BP_GameInstance
│   │   ├── BP_GameMode_Medical
│   │   └── BP_PlayerController_VR
│   ├── UI/
│   │   ├── WBP_MainMenu
│   │   └── WBP_MedicalDataPanel
│   └── DataStructures/
│       ├── STRUCT_ECGResponse
│       ├── STRUCT_HeartRate
│       └── STRUCT_RegionHealth
├── Anatomical/
│   └── Cardiovascular/
│       ├── Models/          (3D heart meshes - add in Week 2)
│       ├── Materials/       (Shaders for heart visualization)
│       ├── Blueprints/      (BP_HeartSystem, BP_ECGAnalyzer)
│       └── Textures/
├── Backend/
│   └── RestAPI/
│       ├── BP_RESTClient
│       └── BP_ECGAnalyzer
└── Maps/
    ├── L_MainMenu
    └── L_HeartVisualization
```

**Create these folders manually:**
```
1. Content Browser → Right-click → New Folder
2. Create folder structure as shown above
3. This organization will help as project grows
```

---

### **WEEK 2: 3D Heart Model Acquisition**

#### Option A: Free Model (BodyParts3D)

**Step 1: Download Heart Model**
```
1. Visit: http://lifesciencedb.jp/bp3d/
2. Search: "heart"
3. Download: "Heart (complete)" as OBJ file
4. Save to: C:/3DModels/heart_bodyparts3d.obj
```

**Step 2: Process in Blender (Free Software)**
```
Installation:
1. Download Blender 4.0: https://www.blender.org/download/
2. Install (it's free and open-source)

Import and Clean:
1. Open Blender
2. Delete default cube (Select → Delete)
3. File → Import → Wavefront (.obj)
4. Select heart_bodyparts3d.obj
5. Clean geometry:
   - Tab (Edit Mode)
   - Select All (A)
   - Mesh → Clean Up → Merge by Distance (distance: 0.001)
   - Mesh → Normals → Recalculate Outside
6. Check poly count:
   - Top right corner shows faces/tris
   - Target: <100,000 tris for full heart

Split into 10 Regions (IMPORTANT):
This is manual work but essential for region-based coloring

Region 1: SA Node (Sinoatrial Node)
1. Tab (Edit Mode)
2. Select faces where SA node would be (top right atrium area)
   - Box select (B) or Circle select (C)
   - Select ~500 tris in small region
3. P → Selection (Separate by Selection)
4. Tab (Object Mode)
5. Rename object: Heart_SA_Node
6. Tab (Edit Mode) on main heart object again

Repeat for remaining 9 regions:
- Region 2: RA (Right Atrium) - ~8000 tris
- Region 3: LA (Left Atrium) - ~8000 tris
- Region 4: AV Node (Atrioventricular) - ~500 tris (between atria and ventricles)
- Region 5: Bundle_His - ~1000 tris (central conduction pathway)
- Region 6: RBBB (Right Bundle Branch) - ~2000 tris
- Region 7: LBBB (Left Bundle Branch) - ~2000 tris
- Region 8: Purkinje (Fibers) - ~3000 tris (inner ventricular walls)
- Region 9: RV (Right Ventricle) - ~12000 tris
- Region 10: LV (Left Ventricle) - ~15000 tris

Reference Image for Region Locations:
- Use Google Images: "heart conduction system anatomy"
- SA node: Small region at top of right atrium
- AV node: Between atria and ventricles
- Ventricles: Large lower chambers

UV Unwrap (For Texturing):
1. Select each region object
2. Tab (Edit Mode) → Select All (A)
3. U → Smart UV Project
4. Check UV layout: UV Editing workspace (top tabs)
5. Ensure no overlapping UV islands

Export for UE5:
1. Select all 10 region objects + base heart (Shift+click)
2. File → Export → FBX (.fbx)
3. Export Settings:
   - Path Mode: Copy
   - Forward: -Z Forward
   - Up: Y Up
   - Apply Scalings: FBX All
   - Apply Transform: ON
   - Smoothing: Face
4. Save as: heart_regions.fbx
5. Also export each region separately (for LODs):
   - Select SA_Node only
   - Export as: SM_Heart_SA_Node.fbx
   - Repeat for all 10 regions
```

**Step 3: Import to UE5**
```
1. In UE5 Content Browser → Anatomical/Cardiovascular/Models/
2. Drag heart_regions.fbx into Content Browser
3. Import Settings:
   - Skeletal Mesh: False
   - Import Materials: True
   - Import Textures: True
   - Normal Import Method: Import Normals and Tangents
   - Generate Lightmap UVs: True
   - Auto Generate Collision: False (we'll add custom collision)
4. Click "Import All"
5. You should now see:
   - SM_Heart_SA_Node (Static Mesh)
   - SM_Heart_RA
   - SM_Heart_LA
   - ... (all 10 regions)
```

#### Option B: Paid Model (TurboSquid - $100-200)

**Recommended Search Terms:**
```
Site: https://www.turbosquid.com
Search: "anatomical heart 3D model VR"
Filters:
- File Type: FBX
- Rigged: No (static mesh)
- Textured: Yes
- Price: $50-$300

Look for:
- "Human Heart Anatomy 3D Model"
- "Realistic Heart Medical Model"
- Reviews: 4+ stars
- Poly count: 50K-150K triangles
```

**Advantage of Paid Models:**
- Often pre-segmented into regions
- Higher quality textures (2048x2048 or 4096x4096)
- Medical accuracy verified
- UV mapping already done

**Import Process Same as Option A (Step 3)**

---

### **WEEK 3-4: Backend Integration**

#### Create Data Structures (Blueprints)

**Step 1: Create STRUCT_ECGResponse**
```
1. Content Browser → Core/DataStructures/
2. Right-click → Blueprints → Structure
3. Name: STRUCT_ECGResponse
4. Open structure, add variables:
   - TopCondition (String)
   - Confidence (Float)
   - HeartRateBPM (Float)
   - ProcessingTimeMS (Float)
   - Timestamp (String)
   - RegionHealthMap (Map<String, STRUCT_RegionHealth>)
5. Save
```

**Step 2: Create STRUCT_RegionHealth**
```
1. New Structure: STRUCT_RegionHealth
2. Variables:
   - Severity (Float, Range 0-1)
   - ColorR (Float, Range 0-1)
   - ColorG (Float, Range 0-1)
   - ColorB (Float, Range 0-1)
   - ActivationDelayMS (Float)
   - Description (String)
3. Save
```

**Step 3: Create STRUCT_HeartRate**
```
1. New Structure: STRUCT_HeartRate
2. Variables:
   - BPM (Float)
   - RRIntervalsMS (Array of Float)
   - BeatTimestamps (Array of Float)
   - RPeakCount (Integer)
   - LeadUsed (String)
   - LeadQuality (Float)
3. Save
```

#### Create BP_ECGAnalyzer Blueprint

**Step 1: Create Actor Blueprint**
```
1. Content Browser → Backend/RestAPI/
2. Right-click → Blueprint Class → Actor
3. Name: BP_ECGAnalyzer
4. Open blueprint
```

**Step 2: Add Components**
```
1. Components panel (left side)
2. Add Component → VaRest → VaRestRequestJSON
3. Rename to: RESTClient
4. Save
```

**Step 3: Add Variables**
```
Variables panel (bottom left):
1. BackendURL (String, Instance Editable, Default: "http://localhost:5000")
2. ECGSignalData (Array of Array of Float) - stores 4096x12 ECG data
3. CurrentResponse (STRUCT_ECGResponse)
4. bIsAnalyzing (Boolean)
```

**Step 4: Implement AnalyzeECG Function**
```
Event Graph:

Function: AnalyzeECG
Inputs:
- OutputMode (String, default "clinical_expert")

Nodes (Blueprint visual scripting):
1. Create "Construct Json Object" node (VaRest)
2. Add field: "ecg_signal" = ECGSignalData
3. Add field: "output_mode" = OutputMode
4. Connect to RESTClient → Set Request Object
5. RESTClient → Set URL (BackendURL + "/api/ecg/analyze")
6. RESTClient → Set Verb (POST)
7. RESTClient → Set Content Type ("application/json")
8. RESTClient → Process Request
9. Bind event: On Response Received
   → Call custom event: ParseECGResponse

Function: ParseECGResponse
Inputs:
- Response (VaRestRequestJSON)

Nodes:
1. Response → Get Response Code
2. Branch: If code == 200
   - True:
     a. Response → Get Response Object (JSON)
     b. Parse fields:
        - "diagnosis" → "top_condition" → Store in CurrentResponse.TopCondition
        - "diagnosis" → "confidence" → Store in CurrentResponse.Confidence
        - "heart_rate" → "bpm" → Store in CurrentResponse.HeartRateBPM
        - "region_health" → ForEach entry:
          * Key = RegionName (string)
          * Value = RegionHealthData (JSON object)
          * Create STRUCT_RegionHealth
          * Add to CurrentResponse.RegionHealthMap
     c. Call custom event: OnAnalysisComplete
   - False:
     - Print error to Output Log
     - Call custom event: OnAnalysisError

Event Dispatcher: OnAnalysisComplete
- Allows other blueprints to listen for when analysis finishes
```

**Step 5: Load Sample ECG Data**
```
Function: LoadSampleECG
Inputs:
- FileName (String, default "sample_normal.json")

Nodes:
1. Get game instance → Get project directory
2. Construct path: ProjectDir + "/Backend/dummy_data/" + FileName
3. Load File to String (File I/O)
4. Parse JSON String → Get "ecg_signal" field
5. Convert to Array of Array of Float
6. Store in ECGSignalData variable

Note: In packaged game, you'll need to include JSON files in Content/Data/
For now, reading from Backend folder works in editor
```

**Step 6: Test in Editor**
```
1. Place BP_ECGAnalyzer in level (drag from Content Browser)
2. Select it → Details panel → Set BackendURL to "http://localhost:5000"
3. Event Graph → Add Event BeginPlay:
   - Call LoadSampleECG("sample_normal.json")
   - Delay 1 second (wait for load)
   - Call AnalyzeECG("clinical_expert")
4. Bind OnAnalysisComplete event:
   - Print "Analysis Complete!" to screen
   - Print CurrentResponse.TopCondition to Output Log
   - Print CurrentResponse.Confidence to Output Log
5. Save, compile
6. Ensure Backend is running: python Backend/ecg_api.py
7. Click Play (PIE)
8. Check Output Log:
   - Should see: "Analysis Complete!"
   - Should see: "Top Condition: sinus_bradycardia"
   - Should see: "Confidence: 0.78"

If you see this, congratulations! Backend integration is working!
```

---

### **WEEK 5-6: Heart Visualization**

#### Create Master Material

**Step 1: Create M_Heart_Dynamic Material**
```
1. Content Browser → Anatomical/Cardiovascular/Materials/
2. Right-click → Material
3. Name: M_Heart_Dynamic
4. Open material editor
```

**Step 2: Material Graph (Visual Scripting for Shaders)**
```
Parameters (Right panel → Add Parameter):
1. SeverityColor (Vector3, Default: Green [0,1,0])
2. Severity (Scalar, Default: 0.0, Range: 0-1)
3. PulseIntensity (Scalar, Default: 0.0, Range: 0-1)
4. BaseColorTexture (Texture2D, Optional)

Material Graph Nodes:

Base Color Logic:
1. If BaseColorTexture exists:
   - Texture Sample (BaseColorTexture)
   - Lerp node:
     * A = Texture Color
     * B = SeverityColor
     * Alpha = Severity * 0.7
   - Connect to Base Color output
2. Else:
   - SeverityColor → Base Color output

Emissive (Pulsing Glow):
1. SeverityColor (multiply by) PulseIntensity (multiply by) 2.0
2. Connect to Emissive Color output

Roughness:
1. Constant: 0.6
2. Connect to Roughness output

Normal (if have normal map):
1. NormalTexture parameter (Texture2D)
2. Texture Sample → Connect to Normal output

Output Connections:
- Base Color: Connected
- Emissive: Connected
- Roughness: Connected
- Normal: Connected (if texture available)

Save Material
```

**Step 3: Create Material Instances**
```
For each of 10 regions:
1. Right-click M_Heart_Dynamic → Create Material Instance
2. Name: MI_Heart_SA_Node
3. Open instance
4. Check boxes to enable parameters
5. Set SeverityColor to Green [0,1,0] (default healthy)
6. Set Severity to 0.0
7. Save

Repeat for all regions:
- MI_Heart_SA_Node
- MI_Heart_RA
- MI_Heart_LA
- MI_Heart_AV_Node
- MI_Heart_Bundle_His
- MI_Heart_RBBB
- MI_Heart_LBBB
- MI_Heart_Purkinje
- MI_Heart_RV
- MI_Heart_LV
```

#### Create BP_HeartRegionManager

**Step 1: Create Actor Blueprint**
```
1. Content Browser → Anatomical/Cardiovascular/Blueprints/
2. New Blueprint Class → Actor
3. Name: BP_HeartRegionManager
4. Open blueprint
```

**Step 2: Add Heart Region Components**
```
Components panel:
1. Add Component → Static Mesh
2. Rename: SM_SA_Node
3. Details → Static Mesh → Select SM_Heart_SA_Node
4. Details → Materials → Element 0 → MI_Heart_SA_Node
5. Repeat for all 10 regions:
   - SM_RA, SM_LA, SM_AV_Node, etc.
6. Position components:
   - Root component at (0,0,0)
   - All regions should align to form complete heart
   - Use Transform tools (W for translate, E for rotate, R for scale)
```

**Step 3: Add Variables**
```
1. RegionMaterials (Map<String, Material Instance Dynamic>)
2. CurrentRegionHealth (Map<String, STRUCT_RegionHealth>)
3. AnimationSpeed (Float, Default: 1.0)
4. CurrentBPM (Float, Default: 72.0)
```

**Step 4: Implement InitializeRegions Function**
```
Function: InitializeRegions

Nodes:
1. ForEach region name in ["sa_node", "ra", "la", "av_node", ...]:
   a. Get corresponding Static Mesh Component (e.g., SM_SA_Node)
   b. Get material from component (Element 0)
   c. Create Dynamic Material Instance from material
   d. Add to RegionMaterials map (Key: region name, Value: dynamic material)
   e. Set default parameters:
      - SetScalarParameterValue("Severity", 0.0)
      - SetVectorParameterValue("SeverityColor", Green)
2. Print "Heart regions initialized" to Output Log
```

**Step 5: Implement UpdateRegionHealth Function**
```
Function: UpdateRegionHealth
Inputs:
- RegionHealthData (Map<String, STRUCT_RegionHealth>)

Nodes:
1. Store RegionHealthData in CurrentRegionHealth variable
2. ForEach entry in RegionHealthData:
   a. RegionName = entry.Key
   b. HealthData = entry.Value (STRUCT_RegionHealth)
   c. Get material from RegionMaterials[RegionName]
   d. Update material parameters:
      - SetScalarParameterValue("Severity", HealthData.Severity)
      - SetVectorParameterValue("SeverityColor",
          MakeColor(HealthData.ColorR, HealthData.ColorG, HealthData.ColorB))
   e. Print "Updated region: {RegionName}, Severity: {HealthData.Severity}"
```

**Step 6: Implement Electrical Activation Animation**
```
Function: StartHeartbeatAnimation
Inputs:
- HeartRateBPM (Float)

Nodes:
1. Calculate beat interval: BeatIntervalMS = 60000 / HeartRateBPM
2. Create Timeline:
   - Name: HeartbeatTimeline
   - Length: BeatIntervalMS / 1000 (convert to seconds)
   - Loop: True
   - Float Track: PulseIntensity
     * Keyframe 0.0s: Value 0.0
     * Keyframe 0.15s: Value 1.0 (peak intensity)
     * Keyframe 0.3s: Value 0.0 (fade out)
3. Timeline → Update event:
   a. Get current time in milliseconds: CurrentTimeMS
   b. ForEach region in CurrentRegionHealth:
      - ActivationDelay = region.ActivationDelayMS
      - TimeSinceActivation = CurrentTimeMS - ActivationDelay
      - If (0 <= TimeSinceActivation < 150ms):
        * Calculate PulseIntensity = Sin(TimeSinceActivation / 150 * PI)
        * Material → SetScalarParameterValue("PulseIntensity", PulseIntensity)
      - Else:
        * Material → SetScalarParameterValue("PulseIntensity", 0.0)
4. Timeline → Play

Result: Regions will light up (glow) in sequence based on activation delays
```

**Step 7: Integrate with BP_ECGAnalyzer**
```
1. In BP_ECGAnalyzer → OnAnalysisComplete event:
   a. Get reference to BP_HeartRegionManager (Get Actor of Class)
   b. Call UpdateRegionHealth(CurrentResponse.RegionHealthMap)
   c. Call StartHeartbeatAnimation(CurrentResponse.HeartRateBPM)
```

**Step 8: Test Complete System**
```
1. Place BP_HeartRegionManager in level
2. Place BP_ECGAnalyzer in level (if not already)
3. Press Play (PIE)
4. Watch heart:
   - Regions should change color based on severity
   - SA node starts at 0ms (no delay) → glows first
   - Right atrium glows at 25ms
   - Left atrium glows at 30ms
   - AV node glows at 50ms
   - Ventricles glow last at 200ms
   - Cycle repeats based on heart rate (e.g., every 833ms for 72 BPM)

Expected Behavior for sample_normal.json:
- Most regions: Green (healthy, severity ~0-0.2)
- Some regions: Slight yellow tint if mild condition
- Pulsing glow synchronized to heart rate
```

---

### **WEEK 7-8: VR Interaction**

#### Implement Grab and Rotate

**Step 1: Create BP_VRInteractionManager**
```
1. Content Browser → Core/Blueprints/
2. New Blueprint Class → Actor
3. Name: BP_VRInteractionManager
4. Open blueprint
```

**Step 2: Add Motion Controller Components**
```
Components:
1. Add Component → Motion Controller Component
   - Name: MotionController_Left
   - Details → Motion Source: Left
2. Add Component → Motion Controller Component
   - Name: MotionController_Right
   - Details → Motion Source: Right
3. Add Component → Widget Interaction Component (to MotionController_Right)
   - For clicking UI buttons in VR
```

**Step 3: Variables**
```
1. GrabbedActor (Actor Reference)
2. InitialGrabTransform (Transform)
3. InteractionDistance (Float, Default: 300.0 cm)
```

**Step 4: Implement Grab Logic**
```
Event: OnGripPressed_Left (Input Action)
Nodes:
1. Line Trace from MotionController_Left forward (InteractionDistance)
2. If hit BP_HeartRegionManager:
   a. Store in GrabbedActor
   b. Store GrabbedActor.GetActorTransform() in InitialGrabTransform
   c. Attach GrabbedActor to MotionController_Left (KeepWorldTransform)
   d. Play Haptic Feedback on left controller (intensity: 0.5, duration: 0.1s)

Event: OnGripReleased_Left
Nodes:
1. If GrabbedActor is valid:
   a. Detach from MotionController_Left
   b. Set GrabbedActor = None
```

**Step 5: Implement Two-Hand Scale**
```
Event: Tick (if both grips pressed)
Nodes:
1. If (Left grip pressed AND Right grip pressed AND GrabbedActor valid):
   a. CurrentDistance = Vector.Distance(Left.Location, Right.Location)
   b. ScaleFactor = CurrentDistance / InitialDistance
   c. GrabbedActor.SetActorScale3D(OriginalScale * ScaleFactor)
```

#### Implement Region Selection

**Step 1: Add to BP_VRInteractionManager**
```
Variables:
1. SelectedRegionComponent (Static Mesh Component Reference)
2. OriginalEmissiveIntensity (Float)

Event: OnTriggerPressed_Right (Input Action)
Nodes:
1. Line Trace from MotionController_Right forward (InteractionDistance)
2. If hit heart region mesh:
   a. HitComponent = Hit.Component
   b. Store in SelectedRegionComponent
   c. Get material from HitComponent
   d. SetScalarParameterValue("PulseIntensity", 2.0) - make it glow brighter
   e. Play Haptic Feedback (intensity: 0.3, duration: 0.05s)
   f. Show tooltip with region info (call ShowTooltip function)

Event: OnTriggerReleased_Right
Nodes:
1. If SelectedRegionComponent valid:
   a. Get material
   b. SetScalarParameterValue("PulseIntensity", 0.0) - reset glow
   c. Hide tooltip
   d. SelectedRegionComponent = None
```

**Step 2: Create Tooltip Widget**
```
1. Content Browser → Core/UI/
2. Right-click → User Interface → Widget Blueprint
3. Name: WBP_RegionTooltip
4. Designer view:
   - Add Canvas Panel
   - Add Border (semi-transparent dark background)
   - Add Vertical Box
     * Text Block: Region Name (font size 24)
     * Text Block: "Severity: X.XX" (font size 18)
     * Text Block: Description (font size 16)
   - Size: 400x200 pixels
5. Graph view:
   - Function: UpdateTooltip
     * Inputs: RegionName (String), Severity (Float), Description (String)
     * Set text blocks with input values
```

**Step 3: Implement ShowTooltip Function**
```
In BP_VRInteractionManager:

Function: ShowTooltip
Inputs:
- RegionName (String)
- RegionHealth (STRUCT_RegionHealth)

Nodes:
1. Create Widget: WBP_RegionTooltip
2. Call UpdateTooltip on widget:
   - RegionName
   - RegionHealth.Severity
   - RegionHealth.Description
3. Add to Viewport as World Space Widget:
   - Position: Hit location + (0, 0, 20) cm above
   - Always face camera (billboard)
   - Scale: 0.1 (convert pixels to world units)
4. Store widget reference (to hide later)
```

#### Create Medical Data Panel

**Step 1: Create WBP_MedicalDataPanel**
```
1. Content Browser → Core/UI/
2. New Widget Blueprint: WBP_MedicalDataPanel
3. Designer (layout as shown in plan):
   - Canvas Panel (root)
   - Border (background, 1920x1080 resolution)
   - Vertical Box (content)
     * Text: "CARDIAC DIAGNOSTIC REPORT" (header, font 32)
     * Horizontal Box:
       - Text: "Condition:" (font 24)
       - Text: {TopCondition} (font 24, color: yellow) [bound variable]
     * Progress Bar: Confidence (0-100%)
     * Text: "Heart Rate: {BPM} BPM" [bound]
     * Text: "Rhythm: {Rhythm}" [bound]
     * Scroll Box:
       - Text: {ClinicalInterpretation} (rich text, scrollable)
     * Buttons:
       - Button: "View Beat Details"
       - Button: "Close Panel"
```

**Step 2: Implement UpdateData Function**
```
Function: UpdateData
Inputs:
- ECGResponse (STRUCT_ECGResponse)

Graph:
1. TopCondition text → Set Text(ECGResponse.TopCondition)
2. Confidence progress bar → Set Percent(ECGResponse.Confidence)
3. BPM text → Set Text(Format: "{0} BPM", ECGResponse.HeartRateBPM)
4. Interpretation text → Set Text(ECGResponse.ClinicalInterpretation)
```

**Step 3: Spawn Panel in VR**
```
In BP_VRInteractionManager:

Function: ShowMedicalDataPanel
Inputs:
- ECGResponse (STRUCT_ECGResponse)

Nodes:
1. Create Widget: WBP_MedicalDataPanel
2. Call UpdateData(ECGResponse)
3. Add to Viewport as Widget Component:
   - Create Widget Component (attached to scene)
   - Position: 150cm in front of player camera
   - Rotation: Face camera
   - Widget Class: WBP_MedicalDataPanel
   - Draw Size: 1920x1080
   - Scale: 0.1 (world space)
4. Enable Widget Interaction on right controller
   - Allow clicking buttons in VR

Trigger:
- Call ShowMedicalDataPanel when ECG analysis completes
- Bind to BP_ECGAnalyzer.OnAnalysisComplete event
```

#### Implement Teleportation

**Step 1: Add to BP_VRInteractionManager**
```
Variables:
1. TeleportTarget (Vector)
2. bShowingTeleportArc (Boolean)

Event: OnThumbstickPress_Left
Nodes:
1. If thumbstick Y-axis > 0.5:
   a. Show teleport arc (parabolic trajectory from controller)
   b. Line trace to find valid floor location
   c. Display teleport target indicator (decal or mesh)
   d. Store location in TeleportTarget
2. If thumbstick released:
   a. Teleport player to TeleportTarget
   b. Hide teleport arc
   c. Play haptic feedback

Teleport Logic:
- VR Pawn → SetActorLocation(TeleportTarget)
- Smooth transition (optional): Lerp over 0.2 seconds
```

#### Performance Optimization

**Step 1: Profile Performance**
```
In UE5 Editor:
1. PIE (Play In Editor) with VR preview
2. Press ~ (tilde) to open console
3. Type: stat fps (shows frame rate)
4. Type: stat unit (shows CPU/GPU/Draw time)
5. Type: stat gpu (detailed GPU profiling)

Target Metrics:
- Frame Rate: 72 FPS (no drops below 60)
- Frame Time: <13.9ms (1000ms / 72 FPS)
- GPU Time: <11ms
- Draw Calls: <200
```

**Step 2: Optimize Materials**
```
1. Open M_Heart_Dynamic material
2. Click "Stats" button (top toolbar)
3. Check shader complexity:
   - Instructions: Should be <150
   - Texture Samples: <8
4. If too complex:
   - Remove unnecessary nodes
   - Simplify color blending logic
   - Use vertex color instead of textures where possible
```

**Step 3: Add LODs (Level of Detail)**
```
For each heart region mesh:
1. Open Static Mesh Editor (double-click SM_Heart_SA_Node)
2. Details panel → LOD Settings:
   - LOD 0: 100% (current mesh)
   - Auto generate LOD 1: 50% reduction
   - Auto generate LOD 2: 75% reduction
3. LOD Distances:
   - LOD 0: 0-50 cm
   - LOD 1: 50-150 cm
   - LOD 2: 150+ cm
4. Click "Apply Changes"
```

**Step 4: Quest 2 Build Settings**
```
Edit → Project Settings → Platforms → Android:
1. Build For → Android (ASTC)
2. Package for Oculus Mobile → Quest 2
3. Support Vulkan → True
4. Minimum SDK → 29
5. Target SDK → 32

Edit → Project Settings → Engine → Rendering:
1. Mobile MSAA → 2x (balance quality/performance)
2. Mobile HDR → False
3. Forward Shading → True
4. Dynamic Shadows → False (static lighting only)
```

**Step 5: Test on Quest 2**
```
1. Connect Quest 2 via USB-C
2. Package Project → Android → Android (ASTC)
3. Wait for build (~15-20 minutes)
4. Install APK:
   - adb install HoloHumanXR.apk
5. Put on Quest 2, launch app
6. Test performance:
   - Smooth 72 FPS?
   - No stuttering when moving?
   - No overheating after 10 minutes?
7. If performance issues:
   - Reduce poly count further
   - Disable emissive glow (expensive)
   - Lower texture resolution to 1024x1024
```

---

### **WEEK 9: Polish and Launch**

#### Final Testing Checklist

**Functional Tests:**
- [ ] Backend connection works (health endpoint responds)
- [ ] Sample ECG data loads successfully
- [ ] Heart regions change color based on severity
- [ ] Electrical activation animation plays
- [ ] Can grab and rotate heart with controllers
- [ ] Can select regions and see tooltips
- [ ] Medical data panel displays correctly
- [ ] Teleportation works
- [ ] All buttons in UI are clickable

**Performance Tests:**
- [ ] Maintains 72 FPS on Quest 2
- [ ] No crashes after 30 minutes of use
- [ ] Memory usage <3.5 GB
- [ ] Battery drain reasonable (<30% per hour)

**Network Tests:**
- [ ] Backend on localhost works
- [ ] Backend on local network IP works (192.168.x.x)
- [ ] Handles backend offline gracefully (shows error message)
- [ ] Handles slow network (timeout after 30 seconds)

**User Experience Tests:**
- [ ] Tutorial explains controls clearly
- [ ] Error messages are user-friendly
- [ ] Text is readable in VR (not too small)
- [ ] Colors are distinguishable (not red-green colorblind unfriendly)
- [ ] Sounds are not too loud

#### Create User Documentation

**File: USER_MANUAL.md**
```markdown
# HoloHuman XR - User Manual

## Setup

1. Install HoloHumanXR.apk on Quest 2
2. Start Python backend on PC:
   ```
   cd Backend
   python ecg_api.py
   ```
3. Find PC's local IP address:
   - Windows: ipconfig
   - Mac/Linux: ifconfig
4. In VR app settings, enter PC IP: e.g., 192.168.1.100
5. Press "Connect to Backend"

## Controls

- **Left Grip:** Grab heart
- **Right Grip:** Grab heart (two-handed scale)
- **Right Trigger:** Select heart region
- **Left Thumbstick Press:** Teleport
- **Menu Button:** Open settings

## Features

- **Real-time ECG Analysis:** Heart updates based on ECG data
- **Region Selection:** Click regions to see severity and info
- **Electrical Animation:** Watch heart's electrical system activate
- **Medical Data Panel:** View detailed diagnostic report

## Troubleshooting

- **"Cannot connect to backend":** Check PC IP address, ensure backend is running
- **Heart not updating:** Press "Reload ECG Data" button
- **Low performance:** Close other apps, restart Quest 2
```

#### Create Demo Video (Optional but Recommended)

**Script:**
```
1. Intro (5 seconds):
   "HoloHuman XR - Interactive VR Cardiac Diagnostic System"

2. Showcase (30 seconds):
   - Put on Quest 2
   - Show grabbing and rotating heart
   - Select SA node → tooltip appears
   - Show electrical activation animation
   - Open medical data panel → read diagnosis

3. Backend Integration (15 seconds):
   - Show Python backend terminal
   - Show API request being processed
   - Show heart updating in real-time

4. Technical Details (10 seconds):
   - "Built with Unreal Engine 5 + Python Flask"
   - "10 anatomical regions visualized"
   - "Real-time ECG analysis with ML"

5. Outro (5 seconds):
   - "Phase 2: Full-body expansion coming soon"
   - GitHub link
```

**Tools:**
- OBS Studio (screen recording)
- Quest 2 casting to PC (for VR footage)
- Video editor: DaVinci Resolve (free) or Adobe Premiere

#### Package for Distribution

**Create Release Build:**
```
1. File → Package Project → Android → Android (ASTC)
2. Build Configuration: Shipping (optimized, no debug symbols)
3. Wait for build completion
4. Resulting APK: HoloHumanXR_Shipping.apk (~500 MB)
```

**Create Installer Package:**
```
Zip file contents:
- HoloHumanXR_Shipping.apk
- USER_MANUAL.md
- README.md (quick start)
- Backend/ folder (Python code)
- requirements.txt
- install_backend.bat (Windows script):
  ```
  python -m venv venv
  venv\Scripts\activate
  pip install -r requirements.txt
  ```
```

**Upload to GitHub Release:**
```
1. Create release: v1.0.0-phase1
2. Title: "HoloHuman XR - Phase 1: Heart System"
3. Description:
   - Feature list
   - Installation instructions
   - System requirements
4. Attach: HoloHumanXR_v1.0.0.zip
5. Tag: v1.0.0
6. Publish release
```

---

## 🎯 Phase 1 Complete!

**You now have:**
- ✅ Functional VR heart visualization app on Quest 2
- ✅ Real-time ECG data integration from backend
- ✅ Interactive VR controls (grab, rotate, select regions)
- ✅ Medical data display panels
- ✅ Electrical activation animation synchronized to heart rate
- ✅ 72 FPS performance target met

**Next Steps (Phase 2):**
1. Plan full-body architecture
2. Acquire 3D models for brain, skeleton, muscles, etc.
3. Expand backend with EEG and blood test endpoints
4. Implement layer toggle system
5. Add more body systems incrementally

---

## 📚 Additional Resources

**UE5 Learning:**
- Unreal Learning Library: https://dev.epicgames.com/community/learning
- VR Template Documentation: https://docs.unrealengine.com/5.4/en-US/vr-template-in-unreal-engine/
- Blueprint Visual Scripting: https://docs.unrealengine.com/5.4/en-US/blueprints-visual-scripting-in-unreal-engine/

**Quest 2 Development:**
- Meta Quest Developer Center: https://developer.oculus.com/
- Testing on Device: https://developer.oculus.com/documentation/native/android/mobile-device-setup/

**VaRest Plugin:**
- Documentation: https://github.com/ufna/VaRest
- API Reference: https://ufna.github.io/VaRest/

**Backend API:**
- Your existing docs: `Backend/API_INTEGRATION_GUIDE.md`
- Sample data: `Backend/dummy_data/*.json`

---

## 🐛 Common Issues and Solutions

**Issue: "VaRest plugin not found"**
- Solution: Edit → Plugins → Search "VaRest" → Enable → Restart

**Issue: "Cannot connect to localhost from Quest 2"**
- Solution: Use PC's local IP address (192.168.x.x), not localhost

**Issue: "Heart mesh not visible in VR"**
- Solution: Check scale (might be too small), set scale to 10x in blueprint

**Issue: "Materials look wrong (all black)"**
- Solution: Check material is set to "Unlit" or has proper lighting setup

**Issue: "Quest 2 performance is bad (<30 FPS)"**
- Solution: Reduce poly count, disable shadows, lower texture resolution to 1024x1024

**Issue: "APK install fails"**
- Solution: Enable Developer Mode on Quest 2, USB debugging enabled

---

## ✉️ Support

For questions or issues:
1. Check this guide first
2. Review Backend API documentation
3. Search Unreal Forums: https://forums.unrealengine.com/
4. Post issue on GitHub: [Your repo URL]

---

**Good luck with Phase 1! You've got this! 🚀**
