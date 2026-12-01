## Guidyr 0.2.3 name/classification supplement

assets/bundled-builds/gem-names-330.json derives 836 gem name/classification records from PathOfBuildingCommunity/PathOfBuilding src/Data/Gems.lua at commit 5606cc64fa9f15694e69001a52b90aa968d01a86. The source SHA256 is 3b2a87118b479af1d4fbfa5e8dc580ee20e414288510b9ed41f8a17296c00c61. Source gem data is copyright Grinding Gear Games; existing PoB/GGG notices and licenses remain. Names/colors use explicit strength/dexterity/intelligence classification tags, not inferred damage types. scripts/prepare_gem_names.py reproduces the checksum-verified supplement. No acquisition database was added.

# 0.2.0 local guide reference

The additional 82-entry 3_30 requirements/cost reference reuses the existing pinned PathOfBuildingCommunity/PathOfBuilding MIT data commit 5606cc64fa9f15694e69001a52b90aa968d01a86. Source URL/SHA provenance is in Data/test-builds/companion-330-reference.json; manifest SHA256 64cb1acba77e8de1cd10dcbce3cfc4157f81b62c97ce790a15e4b5b5a117a32e. Existing MIT text remains in licenses. No new runtime dependency or author-content redistribution rights are asserted. Original authors' notes and attribution are retained for this private personal-use package. User-supplied official Guidyr artwork remains unchanged.

---

Historical release notes follow. They describe their named versions; the current behavior above takes precedence.

# Third-party notices

## 0.1.5 navigation and official Guidyr artwork

Lailloken Exile-UI MIT revision535086b120c7f6b8c669903a0660c1a1c341f1e6 remains the movement/class-origin concept reference. See navigation-provenance.json and PORTABLE-NAVIGATION.md. Existing full MIT notices are retained. No upstream input suppression/timer/runtime was incorporated. The final Guidyr icon was supplied and approved by the user; its PNG is unchanged, with only high-quality ICO resampling. It is Guidyr branding, not a GGG logo or endorsement.

## Lightning Arrow private build integration

MrRonit campaign guide https://mobalytics.gg/poe/builds/lightning-arrow-speed-leveller and actual 3_26 export https://pobb.in/0qoBhvxzdzlt; Fubgun https://mobalytics.gg/poe/profile/fubgun/builds/lightning-arrow-ele-hit-deadeye-guide and actual 3_28 export https://pobb.in/3-Nb9F8iBHuz; archive https://pobarchives.com/build/nBP6KytV / https://pobb.in/i6mhLicgtpWs (3_29). Original authors retain ownership; no public redistribution rights are asserted. Prepared 3.30 targets are explicitly Guidyr-verified conversions, not author publications. Original XML, attribution and hashes remain bundled. Requirements facts use the existing pinned PoB MIT reference described below; no new runtime/code dependency was added. Current unique-item cross-checks are linked in LIGHTNING_ARROW_330.md and guide advice. Full audit: Data/test-builds/lightning-arrow-port-audit.json.

Private personal-use package, not a public distribution. Guidyr application code is project-authored; no conversion-repository source was copied.

| Component | Version/source | Notices |
|---|---|---|
| .NET/Windows Desktop | Self-contained runtime 10.0.12, SDK 10.0.401 | MIT/.NET Foundation and third-party texts retained under licenses |
| SQLite | OS winsqlite3.dll | Real Windows-serviced SQLite; no OS DLL copied. Upstream SQLite is public domain; Windows component terms apply |
| OpenCvSharp4 | 4.13.0.20261107, commit b814c38cfc622d9277bb61f2abaf1b9654e65b38 | Apache-2.0, LICENSE retained |
| OpenCvSharp4.runtime.win.slim | 4.13.0.20261107 | Apache-2.0 package; actual native build information retained in docs/opencv-native-build-information.txt |
| OpenCV/contrib | 4.13.0, OpenCV fe38fc608f6acb8b68953438a62305d8318f4fcd / contrib d99ad2a | Apache-2.0 and native component notices retained |
| Native components | Reported JPEG/WebP/PNG/TIFF/OpenJPEG/OpenEXR/zlib/protobuf/FlatBuffers/OpenCL/Intel IPP 2022.2.0 and related code | Upstream notices, Intel EULAs/readmes/third-party-programs and provenance retained under docs/licenses / packaged licenses |
| Test dependencies | Microsoft.NET.Test.Sdk 17.14.1, xunit 2.9.3, xunit.runner.visualstudio 3.1.4 | MIT upstream projects; development runners are not shipped as application dependencies |
| GGG public data/icons | 3.25.0 at 1b435e5003808bd9ff65d732350e393e8ec07159; 3.30.0 at 550fb34ae7fca9ec4d760a2ac845bb2ba1032ec3; 3.29.0 at 1cc74927e54dae41e34262380d1f9aa9ec02d5d4 | GGG ownership/terms; no general redistribution rights inferred. Sources/hashes in Data/provenance.json and fixtures/provenance.json |
| Public example | https://pobb.in/ZmpjBKYmFuty / https://pobb.in/pob/ZmpjBKYmFuty | Private compatibility fixture; original source/author information retained, no ownership/public-redistribution claim |

The slim package does not ship the separate FFmpeg video plugin, and Guidyr does not use video capture. Native build information can list capabilities of underlying OpenCV; upstream notices are retained conservatively, without claiming that all modules are used.

License texts come from pinned upstream sources and restored runtime packages. licenses/provenance.json records origins and SHA-256. Intel documentation was extracted from the exact archive identified by OpenCV's pinned CMake metadata, after checking its upstream archive checksum. This inventory does not transfer ownership or guarantee rights for public distribution.

PathOfBuildingCommunity/PathOfBuilding (MIT), official skilltree-export and OpenCvSharp were consulted to verify formats. Parsing/transport/discovery/planning code here is original. Main tree visuals are Guidyr geometry/text; public icon crops are used for prepared alignment landmarks.

Guidyr is not affiliated with or endorsed by Grinding Gear Games.

Alpha 0.1.1 bundles 24 unique version-matched public atlas files for private use and the supplied Ranger compatibility fixture https://pobb.in/EBX5mufug4ut. Sources/digests remain in fixtures/provenance.json and Data/provenance.json. Main and wizard artwork now uses frozen atlas crops. No general public redistribution rights are inferred.

## 0.1.2 recognition fixtures

Additional 3_29 allocated/unallocated skill atlases and class-start atlas under fixtures/alignment are exact cached public skilltree-export assets from the existing pinned release, not game installation files or user screenshots. Their provenance/digests are in fixtures/provenance.json. No new game artwork license is implied. The private package continues to include24 unique pinned public atlas files and the same dependency/runtime families.

## Hollow Palm public build snapshot

Hollow Palm Cyclone Slayer — FastAF: https://pobb.in/NCgd_ieVLUw7, public export retrieved through the production importer on 2026-11-25. FastAF attribution is user-provided; original XML/source URL are retained. The snapshot is included for the user's requested private development/testing; upstream authors retain ownership. SHA256 and provenance are in fixtures/provenance.json and assets/bundled-builds/catalog.json. No PoB reference code was copied.


## 0.1.4 Toxic Rain / requirements reference

Requested private build snapshot: Path of Evening, https://mobalytics.gg/poe/builds/toxic-rain-pathfinder and https://pobb.in/gzVTJCkWXFan . Original XML, attribution, source URL and hash are retained. No ownership or general public redistribution rights are claimed.

Gem level/attribute/color and item base requirement facts were derived from PathOfBuildingCommunity/PathOfBuilding commit 5606cc64fa9f15694e69001a52b90aa968d01a86. Individual source URLs and hashes are retained in the bundled requirements JSON and fixtures/provenance.json. Upstream MIT and bundled third-party notices are archived in licenses/PathOfBuilding-MIT-LICENSE.md. No upstream Lua runtime or replacement production dependency was introduced. Key early acquisition/requirement references are linked in TOXIC_RAIN_GUIDE.md.


## MUP manual placement

MIT adaptations: Copyright(c)2022 Lailloken, Exile-UI commit535086b120c7f6b8c669903a0660c1a1c341f1e6; Copyright(c)2026 maxbaecher, poe-tree-overlay commit5e1558ff652bec8091e914644dfb081c762af978. Full root MIT notices retained under licenses. See MUP-REPORT.md for exact functions/algorithms and excluded monitoring/input behavior. No upstream executable or new runtime incorporated.
