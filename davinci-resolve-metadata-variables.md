# DaVinci Resolve Deliver Page - Metadata Variables Reference

Complete list of metadata variables available for custom naming in DaVinci Resolve's Deliver (Render) page.

## How to Use
In the Deliver page, enter these variables in the **File Name** or **File Suffix** fields with the `%` prefix (e.g., `%Scene_%Shot_%Take`).

---

## Clip & Timeline Identifiers

| Variable | Description |
|----------|-------------|
| `%Clip Type` | Type of clip |
| `%Clip Name` | Name of the clip |
| `%EDL Clip Name` | EDL clip name |
| `%Proxy Clip` | Proxy clip indicator |
| `%Timeline Name` | Current timeline name |
| `%Timeline Index` | Timeline index number |
| `%Track` | Current track |
| `%Track 1` - `%Track 24` | Specific track numbers |
| `%Track Name` | Name of the track |
| `%Track Number` | Track number |

---

## Scene & Shot Metadata

| Variable | Description |
|----------|-------------|
| `%Scene` | Scene number/name |
| `%Shot` | Shot number/name |
| `%Take` | Take number |
| `%Shot Type` | Type of shot |
| `%Series #` | Series number |
| `%Episode #` | Episode number |
| `%Episode Name` | Episode name |
| `%Shoot Day` | Day of shoot |
| `%Continuity` | Continuity info |

---

## Camera & Technical

| Variable | Description |
|----------|-------------|
| `%Camera Position` | Camera position |
| `%Cam Format` | Camera format |
| `%Cam FPS` | Camera frame rate |
| `%Cam Roll Angle` | Camera roll |
| `%Camera Pan Angle` | Pan angle |
| `%Camera Tilt Angle` | Tilt angle |
| `%Lens` | Lens info |
| `%Lens Type` | Type of lens |
| `%Focal Point (mm)` | Focal length |
| `%Shutter Speed` | Shutter speed |
| `%Shutter Angle` | Shutter angle |
| `%ISO` | ISO setting |
| `%White Point` | White balance point |
| `%White Balance Tint` | WB tint |
| `%Cam Firmware` | Camera firmware version |
| `%Cam Serial #` | Camera serial number |
| `%Cam TC type` | Timecode type |
| `%Cam ID` | Camera ID |
| `%Lens Serial` | Lens serial number |
| `%3D Rig ID #` | 3D rig identification |
| `%3D Rig Type` | 3D rig type |
| `%Sensor` | Sensor info |
| `%Sensor Area Captured` | Captured sensor area |

---

## Time & Duration

| Variable | Description |
|----------|-------------|
| `%Duration TC` | Duration in timecode |
| `%Start TC` | Start timecode |
| `%End TC` | End timecode |
| `%Start Frame` | Start frame number |
| `%End Frame` | End frame number |
| `%Start Dialog TC` | Dialog start timecode |
| `%End Dialog TC` | Dialog end timecode |
| `%Audio Start TC` | Audio timecode |
| `%Date Modified` | Modification date |
| `%Date Recorded` | Recording date |
| `%Time-lapse Interval` | Interval for time-lapse |
| `%Shot Frame Rate` | Frame rate of shot |
| `%Different Frame Rate` | Different frame rate flag |
| `%Drop Frame` | Drop frame indicator |

---

## Date & Time (System)

| Variable | Description | Format Example |
|----------|-------------|----------------|
| `%Date` | Current date | 2026-03-16 |
| `%Date ISO` | ISO format date | 2026-03-16 |
| `%Date US` | US format date | 03-16-2026 |
| `%Date Year` | Year | 2026 |
| `%Date Month` | Month | 03 |
| `%Date Day` | Day | 16 |
| `%Time 24hr` | 24-hour time | 14:52 |
| `%Time 12hr` | 12-hour time | 02:52 PM |
| `%Time Hour 24hr` | Hour (24h) | 14 |
| `%Time Hour 12hr` | Hour (12h) | 02 |
| `%Time Minutes` | Minutes | 52 |
| `%Time SO` | Time in SO format | |

---

## Audio

| Variable | Description |
|----------|-------------|
| `%Audio Media` | Audio media info |
| `%Audio Sample Rate` | Sample rate |
| `%Audio FPS` | Audio frame rate |
| `%Audio TC Type` | Audio timecode type |
| `%Audio File Type` | Audio file format |
| `%Audio Bit Depth` | Bit depth |
| `%Audio Channels` | Channel count |
| `%Audio Dur TC` | Audio duration |
| `%Audio Offset` | Audio offset |
| `%Synched Audio File Name` | Synced audio filename |
| `%S3D Sync` | 3D sync info |
| `%S3D Eye` | 3D eye info |

---

## File & Path

| Variable | Description |
|----------|-------------|
| `%File Name` | Original filename |
| `%File Path` | Full file path |
| `%File Type` | File type |
| `%Location` | File location |
| `%Subclip` | Subclip indicator |
| `%Proxy` | Proxy status |

---

## Color & Processing

| Variable | Description |
|----------|-------------|
| `%LUT Used On Set` | On-set LUT |
| `%LUT Used` | LUT applied |
| `%LUT 1` | LUT slot 1 |
| `%LUT 2` | LUT slot 2 |
| `%LUT 3` | LUT slot 3 |
| `%Input LUT` | Input LUT |
| `%Input Color Space` | Input color space |
| `%Input Sizing` | Input sizing |
| `%Input Scing Preset` | Input scaling preset |
| `%Mon Color Space` | Monitor color space |
| `%Color Space Notes` | Color space notes |
| `%Color Space Type` | Type of color space |
| `%Tone` | Tone settings |
| `%Colorist` | Colorist name |
| `%Colorist Reviewed` | Review status |
| `%Colorist Notes` | Colorist notes |
| `%Colorist Assist` | Assisting colorist |
| `%Dailies Colorist` | Dailies colorist |
| `%Monitor LUT` | Monitor LUT |
| `%Wardrobe LUT` | Wardrobe LUT |
| `%CDL SOP` | CDL SOP values |
| `%CDL SAT` | CDL saturation |
| `%HDR Graded` | HDR grading status |

---

## Production & Crew

| Variable | Description |
|----------|-------------|
| `%Producer` | Producer name |
| `%Director` | Director name |
| `%Asst Director` | Assistant director |
| `%2nd Dir Asst` | 2nd AD |
| `%DOP` | Director of photography |
| `%2nd DOP` | 2nd unit DOP |
| `%DOP Reviewed` | DOP review status |
| `%Cam Operator` | Camera operator |
| `%Cam Asst` | Camera assistant |
| `%Unit Manager` | Unit manager |
| `%Line Producer` | Line producer |
| `%Production Co` | Production company |
| `%Production Asst` | Production assistant |
| `%Asst Producer` | Assistant producer |
| `%Post Producer` | Post producer |
| `%Sound Mixer` | Sound mixer |
| `%Script Supervisor` | Script supervisor |
| `%Focus Puller` | Focus puller |
| `%Key Grip` | Key grip |
| `%Data Wrangler` | Data wrangler |
| `%Digital Tech` | Digital technician |
| `%VFX Supervisor` | VFX supervisor |
| `%VFX Shot #` | VFX shot number |
| `%VFX Mirror Ball` | VFX mirror ball info |
| `%VFX Grey Ball` | VFX grey ball info |
| `%VFX Notes` | VFX notes |
| `%VFX Susr Reviewed` | VFX supervisor reviewed |

---

## Notes & Comments

| Variable | Description |
|----------|-------------|
| `%Gamma Notes` | Gamma notes |
| `%Cam Notes` | Camera notes |
| `%Lens Notes` | Lens notes |
| `%S3D Notes` | 3D notes |
| `%Dialog Notes` | Dialog notes |
| `%Colorist Notes` | Colorist notes |
| `%Reviewers Notes` | Reviewer notes |
| `%Crew Comments` | Crew comments |
| `%Comments` | General comments |
| `%Description` | Description field |
| `%Program Name` | Program name |
| `%Audio Notes` | Audio notes |
| `%App Ratio Notes` | Aspect ratio notes |
| `%Matte Notes` | Matte notes |
| `%Matte Ratio Notes` | Matte ratio notes |

---

## Technical Metadata

| Variable | Description |
|----------|-------------|
| `%Codec: Bitrate` | Codec bitrate |
| `%Codec: Encoder` | Codec encoder |
| `%Render Codec` | Render codec |
| `%Render Resolution` | Render resolution |
| `%Resolution` | Resolution |
| `%Data Level` | Data levels |
| `%Bit Depth` | Bit depth |
| `%Bit Rate` | Bit rate |
| `%Compression Ratio` | Compression ratio |
| `%Good Take` | Good take marker |
| `%Frames` | Frame count |
| `%Has Keyframes` | Keyframe indicator |
| `%Fusion Composition` | Fusion comp indicator |
| `%Magic Mask` | Magic mask info |
| `%Embedded Audio` | Embedded audio flag |
| `%Rig Inverted` | Rig inverted flag |
| `%H-Flip` | Horizontal flip |
| `%V-Flip` | Vertical flip |
| `%Noise Reduction` | NR settings |
| `%Sample Rate (KHz)` | Audio sample rate |

---

## Project & Workflow

| Variable | Description |
|----------|-------------|
| `%Project Name` | Project name |
| `%EDL Event Number` | EDL event number |
| `%EDL Tape Number` | EDL tape number |
| `%Reel Name` | Reel name |
| `%Reel Number` | Reel number |
| `%Reel Type` | Reel type |
| `%Roll Card #` | Roll card number |
| `%Roll #` | Roll number |
| `%Sound Roll #` | Sound roll number |
| `%Category` | Category |
| `%Subcategory` | Subcategory |
| `%Genre` | Genre |
| `%Keywords` | Keywords |
| `%Environment` | Environment |
| `%Day / Night` | Day or night shoot |
| `%Interior / Exterior` | Int/Ext |
| `%Graded` | Graded status |
| `%Tracked` | Tracked status |
| `%Unrendered` | Unrendered indicator |
| `%Collaborative Update` | Collaborative update status |
| `%Continuity Reviewed` | Continuity reviewed |
| `%Director Reviewed` | Director reviewed |
| `%Sound Reviewed` | Sound reviewed |
| `%Clip Directory` | Clip directory |
| `%Send to Studio` | Send to studio marker |
| `%Send to` | Send to location |
| `%End Frame` | End frame |
| `%End Frame (sec)` | End frame in seconds |

---

## Miscellaneous

| Variable | Description |
|----------|-------------|
| `%Filter` | Filter used |
| `%ND Filter` | ND filter info |
| `%Color Chart` | Color chart info |
| `%Grey Chart` | Grey chart info |
| `%Lens Chart` | Lens chart |
| `%Safe Area` | Safe area settings |
| `%Framing Chart` | Framing chart |
| `%State TC` | State timecode |
| `%Deck Serial #` | Deck serial |
| `%Deck Firmware` | Deck firmware |
| `%2nd Continuity` | 2nd continuity |
| `%Usage` | Usage info |
| `%IA` | IA info |
| `%Move` | Move info |
| `%Eye` | Eye info |
| `%Distance` | Distance info |
| `%Editing Asst` | Editing assistant |
| `%Associated Mattes` | Associated mattes |
| `%Stills` | Stills indicator |
| `%RAW` | RAW indicator |
| `%FG` | Foreground |
| `%BG` | Background |
| `%Keycode` | Keycode |
| `%Video` | Video info |
| `%Audio` | Audio info |
| `%Editor` | Editor name |
| `%2nd Dr` | 2nd director |
| `%Group` | Group name |
| `%Convergence Adj` | Convergence adjustment |
| `%Aux 1` | Aux channel 1 |
| `%Aux 2` | Aux channel 2 |

---

## Usage Examples

### Basic Scene/Shot/Take naming:
