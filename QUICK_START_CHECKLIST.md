# HoloHuman XR - Quick Start Checklist

**Goal:** Get from zero to first VR heart visualization in 7 days

**Prerequisites:**
- Windows PC with decent GPU (GTX 1060+ or equivalent)
- Meta Quest 2 headset
- Python 3.9+ installed (for existing backend)
- ~100 GB free disk space (UE5 is large)

---

## ✅ Week 1 Checklist

### Day 1: Install Unreal Engine 5
- [ ] Download Epic Games Launcher: https://www.unrealengine.com/download
- [ ] Create Epic Games account (free)
- [ ] In Launcher → Library → Install UE 5.4
  - Download size: ~40 GB
  - Install time: 30-60 minutes
  - Space required: ~100 GB total
- [ ] **Test:** Launch UE5, see editor interface

---

### Day 2: Create VR Project
- [ ] Launch UE5 → Create New Project
- [ ] Template: Games → **Virtual Reality**
- [ ] Project Settings:
  - Name: `HoloHumanXR`
  - Location: Choose your preferred path
  - Blueprint (not C++)
  - Target Platform: **Mobile**
  - Quality Preset: Scalable
  - Starter Content: **No** (saves space)
  - Raytracing: **Disabled** (Quest 2 doesn't support)
- [ ] Click **Create** (wait 5-10 min for first-time setup)
- [ ] **Test:** Editor opens, you see VR template level

---

### Day 3: Configure for Quest 2
- [ ] Edit → Plugins → Search "Meta XR" → Enable
- [ ] Restart UE5 Editor (prompt will appear)
- [ ] Edit → Project Settings:
  - **Platforms → Android:**
    - Minimum SDK: 29
    - Target SDK: 32
    - Package for Oculus Mobile: **Quest 2**
    - Support Vulkan: **True**
  - **Engine → Rendering:**
    - Mobile HDR: **False**
    - Mobile MSAA: **2x**
    - Forward Shading: **True**
- [ ] Save settings
- [ ] **Test:** File → Package Project → Android should show Quest 2 option

---

### Day 4: Download 3D Heart Model

**Option A: Free (Recommended for Start)**
- [ ] Visit: http://lifesciencedb.jp/bp3d/
- [ ] Search: "heart"
- [ ] Download: "Heart (complete)" as **OBJ** file
- [ ] Save to: `C:/3DModels/heart.obj`
- [ ] **Backup link:** Use Google Images to find reference anatomy images

**Option B: Paid (If Budget Allows)**
- [ ] Visit TurboSquid: https://www.turbosquid.com
- [ ] Search: "anatomical heart 3D model"
- [ ] Filters: FBX format, Textured, $50-200
- [ ] Purchase and download

---

### Day 5: Process Heart Model in Blender

**Install Blender (if not already):**
- [ ] Download: https://www.blender.org/download/
- [ ] Install (it's free, ~300 MB)
- [ ] Launch Blender

**Import and Clean:**
- [ ] File → Import → Wavefront (.obj) → Select heart.obj
- [ ] Delete default cube (Select → X → Delete)
- [ ] Tab (Edit Mode) → Select All (A)
- [ ] Mesh → Clean Up → Merge by Distance (0.001)
- [ ] Mesh → Normals → Recalculate Outside
- [ ] Check poly count (top-right): Should be <100K tris

**Quick Test Export (Don't split yet):**
- [ ] File → Export → FBX (.fbx)
- [ ] Settings:
  - Path Mode: Copy
  - Forward: -Z Forward
  - Up: Y Up
  - Apply Scalings: FBX All
- [ ] Save as: `heart_test.fbx`
- [ ] **Test:** Import this into UE5 to verify it works

---

### Day 6: Import Heart into UE5

**Create Folder Structure:**
- [ ] In Content Browser → Right-click → New Folder: `Anatomical`
- [ ] Inside Anatomical → New Folder: `Cardiovascular`
- [ ] Inside Cardiovascular → New Folder: `Models`

**Import FBX:**
- [ ] Navigate to Cardiovascular/Models/
- [ ] Drag `heart_test.fbx` into Content Browser
- [ ] Import Settings (popup):
  - Skeletal Mesh: **False**
  - Import Materials: **True**
  - Import Textures: **True**
  - Normal Import Method: **Import Normals**
  - Generate Lightmap UVs: **True**
- [ ] Click **Import All**
- [ ] **Test:** You should see `SM_heart_test` in Content Browser

**Place in Level:**
- [ ] Drag `SM_heart_test` into viewport
- [ ] Set scale: (10, 10, 10) in Details panel (might be too small otherwise)
- [ ] Position: (0, 0, 100) - in front of player start
- [ ] **Test:** Click Play (Alt+P) → You should see heart in VR preview

---

### Day 7: Install VaRest Plugin & Test Backend

**Install VaRest:**
- [ ] Edit → Plugins → Search "VaRest"
- [ ] Click **Install to Engine** (free)
- [ ] Wait for download (~50 MB)
- [ ] Restart UE5 Editor
- [ ] Verify: Edit → Plugins → Installed → VaRest is enabled

**Test Python Backend:**
- [ ] Open terminal in your `Backend/` folder
- [ ] Run: `python ecg_api.py`
- [ ] Should see: "Backend ready!" and "Running on http://localhost:5000"
- [ ] **Test:** Open browser → http://localhost:5000/health
  - Should see JSON: `{"status": "healthy", "model_loaded": true}`

**Create Test Blueprint:**
- [ ] Content Browser → Right-click → Blueprint Class → Actor
- [ ] Name: `BP_APITest`
- [ ] Open blueprint → Event Graph
- [ ] Add nodes:
  1. Event BeginPlay
  2. Construct JSON Request (VaRest)
     - Set URL: `http://localhost:5000/health`
     - Set Verb: **GET**
  3. Process Request (VaRest)
  4. Bind event: On Response Received
  5. Print String (connect to event)
     - String: Response → Get Response Object → Convert to String
- [ ] Compile & Save
- [ ] Drag `BP_APITest` into level
- [ ] **Test:** Click Play → Check Output Log (Window → Output Log)
  - Should see: `{"status":"healthy","model_loaded":true}`

---

## 🎉 Week 1 Complete!

**You now have:**
- ✅ UE5 installed and configured for Quest 2
- ✅ VR project created
- ✅ 3D heart model imported
- ✅ VaRest plugin working
- ✅ Successful backend API call

**Visual Proof:**
- Can see heart mesh in UE5 viewport ✓
- Backend responds to API calls ✓
- Output Log shows JSON response ✓

---

## 📸 Expected Screenshots (Save These!)

Take screenshots at each milestone to track progress:

1. **Day 1:** UE5 Editor welcome screen
2. **Day 2:** HoloHumanXR project created
3. **Day 3:** Meta XR plugin enabled
4. **Day 5:** Heart model in Blender
5. **Day 6:** Heart mesh in UE5 viewport
6. **Day 7:** Output Log showing backend response

Post to social media: "Week 1 of building a VR medical visualization system! 🚀"

---

## 🐛 Common Issues This Week

### Issue 1: "Cannot install UE5 - not enough space"
**Solution:**
- UE5 needs ~100 GB total (40 GB download + 60 GB installed)
- Free up space or install to external drive
- Alternative: Use UE 5.3 (slightly smaller) if disk space is critical

### Issue 2: "Meta XR plugin not found"
**Solution:**
- Must use UE 5.3+ (5.4 recommended)
- Try: Edit → Plugins → Refresh
- If still not found, manually download from: https://developer.oculus.com/downloads/package/unreal-engine-5-integration/

### Issue 3: "Blender won't import OBJ file"
**Solution:**
- Ensure you downloaded OBJ format (not STL or other)
- Try: File → Import → Wavefront (.obj) → Enable "Split by Object"
- If file is corrupted, try re-downloading

### Issue 4: "Heart mesh is invisible in UE5"
**Solution:**
- Check scale - might be too small (try 10x or 100x)
- Check materials - might be black (need lighting)
- Move camera closer (might be far away)

### Issue 5: "VaRest 'Construct JSON Request' node not found"
**Solution:**
- Context-sensitive search: Right-click → Search "Construct JSON"
- Ensure VaRest plugin is enabled (Edit → Plugins)
- Try restarting UE5 Editor

### Issue 6: "Backend says 'Address already in use'"
**Solution:**
- Backend is already running (check taskbar)
- Kill process: `taskkill /F /IM python.exe` (Windows)
- Or change port: Edit `Backend/ecg_api.py`, change port to 5001

---

## 🚀 Next Week Preview (Week 2)

**Goal:** Split heart into 10 regions + create dynamic materials

**Tasks:**
1. Return to Blender, split heart mesh into 10 anatomical regions
2. Export each region as separate FBX
3. Create master material `M_Heart_Dynamic` in UE5
4. Create material instances for each region
5. Write `BP_HeartRegionManager` blueprint

**By end of Week 2, you'll have:**
- 10 heart region meshes
- Dynamic materials that can change color
- Blueprint to control region colors

---

## 💡 Tips for Success

**Time Management:**
- Don't try to do everything in one day
- Follow this checklist step-by-step
- It's okay to take longer than 7 days!

**Learning Resources:**
- Watch UE5 VR tutorials on YouTube while installing (long downloads)
- Join Unreal Slackers Discord for help
- Read UE5 docs when stuck (docs.unrealengine.com)

**Motivation:**
- Remember your goal: Interactive VR heart visualization!
- Celebrate each milestone (heart visible = big win!)
- Share progress on social media (accountability + support)

**Backup Your Work:**
- Use Git for version control (highly recommended)
- Or at minimum: Copy `HoloHumanXR` folder weekly to external drive
- UE5 projects are large (~5-10 GB) but crucial to backup

---

## ✉️ Get Help If Stuck

**Before Asking for Help:**
1. Check this checklist again (did you skip a step?)
2. Check Output Log in UE5 (Window → Output Log) for errors
3. Google the exact error message (usually finds solutions)
4. Check UE5 docs: https://docs.unrealengine.com/5.4/

**Where to Ask:**
- **UE Forums:** https://forums.unrealengine.com/ (official, very helpful)
- **Discord:** Unreal Slackers (https://unrealslackers.org/) (fast responses)
- **Reddit:** r/unrealengine, r/vrdev (community support)
- **Stack Overflow:** Tag `[unreal-engine-4]` (also covers UE5)

**How to Ask:**
- Include exact error message
- Include screenshot of blueprint (if relevant)
- Mention your UE version (5.4)
- Mention target platform (Quest 2)

---

## 🎯 Your Next Step

**Right now, today:**
1. Open Epic Games Launcher
2. Click "Install Engine" for UE 5.4
3. Let it download overnight if needed
4. Come back tomorrow and continue Day 2

**You've got this! 🚀**

The first week is about setup and getting familiar with tools. It might feel slow, but by Week 2-3 you'll be building cool visualizations!

---

## 📋 Printable Checklist (For Your Wall)

```
WEEK 1 GOALS:
☐ Day 1: Install UE5
☐ Day 2: Create VR project
☐ Day 3: Configure Quest 2
☐ Day 4: Download heart model
☐ Day 5: Process in Blender
☐ Day 6: Import to UE5
☐ Day 7: Test backend API

EVIDENCE OF SUCCESS:
☐ Heart visible in UE5 viewport
☐ Backend responds to /health endpoint
☐ Output Log shows JSON response
☐ No compilation errors

WEEK 1 COMPLETE: ___/___/2025
```

Print this and check off each item as you complete it!
