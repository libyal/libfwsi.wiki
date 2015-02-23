# Known Folder identifiers (KNOWNFOLDERID)

Values obtained from:
* MSDN
* KnownFolders.h
* The Name and or LocalizedName value in the Registry key:
```
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Explorer\FolderDescriptions
```

| **GUID** | **Identifier** | **Related CSIDL** | **Description** | **Default location** |
| --- | --- | --- | --- | --- |
| {008ca0b1-55b4-4c56-b8a8-4de4b299d3be} | FOLDERID_AccountPictures | | Account Pictures | %APPDATA%\Microsoft\Windows\AccountPictures |
| {00bcfc5a-ed94-4e48-96a1-3f6217f21990} | FOLDERID_RoamingTiles | | Roaming Tiles | %LOCALAPPDATA%\Microsoft\Windows\RoamingTiles |
| {0139d44e-6afe-49f2-8690-3dafcae6ffb8} | FOLDERID_CommonPrograms | CSIDL_COMMON_PROGRAMS | (Common) Programs | %ALLUSERSPROFILE%\Microsoft\Windows\Start Menu\Programs |
| {0482af6c-08f1-4c34-8c90-e17ec98b1e17} | FOLDERID_PublicUserTiles | | Public Account Pictures | %PUBLIC%\AccountPictures |
| {054fae61-4dd8-4787-80b6-090220c4b700} | FOLDERID_GameTasks | | Game Explorer (Game Tasks) | %LOCALAPPDATA%\Microsoft\Windows\GameExplorer |
| {0762d272-c50a-4bb0-a382-697dcd729b80} | FOLDERID_UserProfiles | | Users (User Profiles) | %SYSTEMDRIVE%\Users |
| {0ac0837c-bbf8-452a-850d-79d08e667ca7} | FOLDERID_ComputerFolder | CSIDL_DRIVES | Computer (My Computer) | |
| {0d4c3db6-03a3-462f-a0e6-08924c41b5d4} | FOLDERID_SearchHistory | | History | %LOCALAPPDATA%\Microsoft\Windows\ConnectedSearch\History |
| {0f214138-b1d3-4a90-bba9-27cbc0c5389a} | FOLDERID_SyncSetupFolder | | Sync Setup | |
| {15ca69b3-30ee-49c1-ace1-6b5ec372afb5} | FOLDERID_SamplePlaylists | | Sample Playlists | %PUBLIC%\Music\Sample Playlists |
| {1777f761-68ad-4d8a-87bd-30b759fa33dd} | FOLDERID_Favorites | CSIDL_COMMON_FAVORITES, CSIDL_FAVORITES | Favorites | %USERPROFILE%\Favorites |
| {18989b1d-99b5-455b-841c-ab7c74e4ddfc} | FOLDERID_Videos | CSIDL_MYVIDEO | Videos (My Video) | %USERPROFILE%\Videos |
| {190337d1-b8ca-4121-a639-6d472d16972a} | FOLDERID_SearchHome | | Search Results (Search Home) | |
| {1a6fdba2-f42d-4358-a798-b74d745926c5} | FOLDERID_RecordedTVLibrary | | Recorded TV | %PUBLIC%\RecordedTV.library-ms |
| {1ac14e77-02e7-4e5d-b744-2eb1ae5198b7} | FOLDERID_System | CSIDL_SYSTEM | System32 (System) | %WINDIR%\System32 |
| {1b3ea5dc-b587-4786-b4ef-bd1dc332aeae} | FOLDERID_Libraries | | Libraries | %APPDATA%\Microsoft\Windows\Libraries |
| {1e87508d-89c2-42f0-8a7e-645a0f50ca58} | FOLDERID_AppsFolder | | Applications | |
| {2112ab0a-c86a-4ffe-a368-0de96e47012e} | FOLDERID_MusicLibrary | | Music | %APPDATA%\Microsoft\Windows\Libraries\Music.library-ms |
| {2400183a-6185-49fb-a2d8-4a392a602ba3} | FOLDERID_PublicVideos | CSIDL_COMMON_VIDEO | Public Videos (Common Video) | %PUBLIC%\Videos |
| {24d89e24-2f19-4534-9dde-6a6671fbb8fe} | FOLDERID_SkyDriveDocuments | | One Drive Documents | %USERPROFILE%\OneDrive\Documents |
| {289a9a43-be44-4057-a41b-587a76d7e7f9} | FOLDERID_SyncResultsFolder | | Sync Results | |
| {2a00375e-224c-49de-b8d1-440df7ef3ddc} | FOLDERID_LocalizedResourcesDir | CSIDL_RESOURCES_LOCALIZED | Localized Resources (Directory) | %WINDIR%\resources\0409 (code page) |
| {2b0f765d-c0e9-4171-908e-08a611b84ff6} | FOLDERID_Cookies | CSIDL_COOKIES | Cookies | %APPDATA%\Microsoft\Windows\Cookies |
| {2c36c0aa-5812-4b87-bfd0-4cd0dfb19b39} | FOLDERID_OriginalImages | | Original Images | %LOCALAPPDATA%\Microsoft\Windows Photo Gallery\Original Images |
| {3214fab5-9757-4298-bb61-92a9deaa44ff} | FOLDERID_PublicMusic | CSIDL_COMMON_MUSIC | Public Music (Common Music) | %PUBLIC%\Music |
| {339719b5-8c47-4894-94c2-d8f77add44a6} | FOLDERID_SkyDrivePictures | | One Drive Pictures | %USERPROFILE%\OneDrive\Pictures |
| {33e28130-4e1e-4676-835a-98395c3bc3bb} | FOLDERID_Pictures | CSIDL_MYPICTURES | Pictures (My Pictures) | %USERPROFILE%\Pictures |
| {352481e8-33be-4251-ba85-6007caedcf9d} | FOLDERID_InternetCache | CSIDL_INTERNET_CACHE | Internet Cache (Temporary Internet Files) | %LOCALAPPDATA%\Microsoft\Windows\Temporary Internet Files |
| {374de290-123f-4565-9164-39c4925e467b} | FOLDERID_Downloads | | Downloads | %USERPROFILE%\Downloads |
| {3d644c9b-1fb8-4f30-9b45-f670235f79c0} | FOLDERID_PublicDownloads | | Public Downloads (Common Downloads) | %PUBLIC%\Downloads |
| {3eb685db-65f9-4cf6-a03a-e3ef65729f3d} | FOLDERID_RoamingAppData | CSIDL_APPDATA | Roaming Application Data (Roaming) | %APPDATA%, %USERPROFILE%\AppData\Roaming |
| {43668bf8-c14e-49b2-97c9-747784d784b7} | FOLDERID_SyncManagerFolder | | Sync Center (Sync Manager) | |
| {48daf80b-e6cf-4f4e-b800-0e69d84ee384} | FOLDERID_PublicLibraries | | Libraries | %ALLUSERSPROFILE%\Microsoft\Windows\Libraries |
| {491e922f-5643-4af4-a7eb-4e7a138d8174} | FOLDERID_VideosLibrary | | Videos | %APPDATA%\Microsoft\Windows\Libraries\Videos.library-ms |
| {4bd8d571-6d19-48d3-be97-422220080e43} | FOLDERID_Music | CSIDL_MYMUSIC | Music (My Music) | %USERPROFILE%\Music |
| {4bfefb45-347d-4006-a5be-ac0cb0567192} | FOLDERID_ConflictFolder | | Conflicts | |
| {4c5c32ff-bb9d-43b0-b5b4-2d72e54eaaa4} | FOLDERID_SavedGames | | Saved Games | %USERPROFILE%\Saved Games |
| {4d9f7874-4e0c-4904-967b-40b0d20c3e4b} | FOLDERID_InternetFolder | CSIDL_INTERNET | Internet (The Internet) | |
| {52528a6b-b9e3-4add-b60d-588c2dba842d} | FOLDERID_HomeGroup | | Homegroup | |
| {52a4f021-7b75-48a9-9f6b-4b87a210bc8f} | FOLDERID_QuickLaunch | | Quick Launch | %APPDATA%\Microsoft\Internet Explorer\Quick Launch |
| {56784854-c6cb-462b-8169-88e350acb882} | FOLDERID_Contacts | | Contacts | |
| {5b3749ad-b49f-49c1-83eb-15370fbd4882} | FOLDERID_TreeProperties | | Tree Properties | |
| {5cd7aee2-2219-4a67-b85d-6c9ce15660cb} | FOLDERID_UserProgramFiles | | Programs | %LOCALAPPDATA%\Programs |
| {5ce4a5e9-e4eb-479d-b89f-130c02886155} | FOLDERID_DeviceMetadataStore | | Device Metadata Store | %ALLUSERSPROFILE%\Microsoft\Windows\DeviceMetadataStore |
| {5e6c858f-0e22-4760-9afe-ea3317b67173} | FOLDERID_Profile | CSIDL_PROFILE | Profile (User's name %USERNAME%) | %USERPROFILE%, %SYSTEMDRIVE%\Users\%USERNAME% |
| {625b53c3-ab48-4ec1-ba1f-a1ef4146fc19} | FOLDERID_StartMenu | CSIDL_STARTMENU | Start Menu | %APPDATA%\Microsoft\Windows\Start Menu |
| {62ab5d82-fdc1-4dc3-a9dd-070d1d495d97} | FOLDERID_ProgramData | CSIDL_COMMON_APPDATA | Program Data | %ALLUSERSPROFILE%, %PROGRAMDATA%, %SYSTEMDRIVE%\ProgramData |
| {6365d5a7-0f0d-45e5-87f6-0da56b6a4f7d} | FOLDERID_ProgramFilesCommonX64 | | Common Files (x64) | %PROGRAMFILES%\Common Files |
| {69d2cf90-fc33-4fb7-9a0c-ebb0f0fcb43c} | FOLDERID_PhotoAlbums | | Slide Shows (Photo Albums) | %USERPROFILE%\Pictures\Slide Shows |
| {6d809377-6af0-444b-8957-a3773f02200e} | FOLDERID_ProgramFilesX64 | | Program Files (x64) | %PROGRAMFILES%, %SYSTEMDRIVE%\Program Files |
| {6f0cd92b-2e97-45d1-88ff-b0d186b8dedd} | FOLDERID_ConnectionsFolder | CSIDL_CONNECTIONS | Network Connections | |
| {724ef170-a42d-4fef-9f26-b60e846fba4f} | FOLDERID_AdminTools | CSIDL_ADMINTOOLS | Administrative Tools | %APPDATA%\Microsoft\Windows\Start Menu\Programs\Administrative Tools |
| {767e6811-49cb-4273-87c2-20f355e1085b} | FOLDERID_SkyDriveCameraRoll | | One Drive Camera Roll | %USERPROFILE%\OneDrive\Pictures\Camera Roll |
| {76fc4e2d-d6ad-4519-a663-37bd56068185} | FOLDERID_PrintersFolder | CSIDL_PRINTERS | Printers | |
| {7b0db17d-9cd2-4a93-9733-46cc89022e7c} | FOLDERID_DocumentsLibrary | | Documents | %APPDATA%\Microsoft\Windows\Libraries\Documents.library-ms |
| {7b396e54-9ec5-4300-be0a-2482ebae1a26} | FOLDERID_SidebarDefaultParts | | Default Gadgets (Sidebar Default Parts) | %PROGRAMFILES%\Windows Sidebar\Gadgets |
| {7c5a40ef-a0fb-4bfc-874a-c0f2e0b9fa8e} | FOLDERID_ProgramFilesX86 | CSIDL_PROGRAM_FILESX86 | Program Files (x86) | %PROGRAMFILES(X86)% (%SYSTEMDRIVE%\Program Files (x86)) |
| {7d1d3a04-debb-4115-95cf-2f29da2920da} | FOLDERID_SavedSearches | | Saved Searches (Searches) | %USERPROFILE%\Searches |
| {7e636bfe-dfa9-4d5e-b456-d7b39851d8a9} | FOLDERID_SearchTemplates | | Templates | %LOCALAPPDATA%\Microsoft\Windows\ConnectedSearch\Templates |
| {82a5ea35-d9cd-47c5-9629-e15d2f714e6e} | FOLDERID_CommonStartup | CSIDL_COMMON_STARTUP, CSIDL_COMMON_ALTSTARTUP | (Common) Startup | %ALLUSERSPROFILE%\Microsoft\Windows\Start Menu\Programs\StartUp |
| {82a74aeb-aeb4-465c-a014-d097ee346d63} | FOLDERID_ControlPanelFolder | CSIDL_CONTROLS | Control Panel | |
| {859ead94-2e85-48ad-a71a-0969cb56a6cd} | FOLDERID_SampleVideos | | Sample Videos | %PUBLIC%\Videos\Sample Videos |
| {8983036c-27c0-404b-8f08-102d10dcfd74} | FOLDERID_SendTo | CSIDL_SENDTO | Send To | %APPDATA%\Microsoft\Windows\SendTo |
| {8ad10c31-2adb-4296-a8f7-e4701232c972} | FOLDERID_ResourceDir | CSIDL_RESOURCES | Resources (Resources Directory) | %WINDIR%\Resources |
| {905e63b6-c1bf-494e-b29c-65b732d3d21a} | FOLDERID_ProgramFiles | CSIDL_PROGRAM_FILES | Program Files | %PROGRAMFILES%, %SYSTEMDRIVE%\Program Files |
| {9274bd8d-cfd1-41c3-b35e-b13f55a758f4} | FOLDERID_PrintHood | CSIDL_PRINTHOOD | Printer Shortcuts (PrintHood) | %APPDATA%\Microsoft\Windows\Printer Shortcuts |
| {98ec0e18-2098-4d44-8644-66979315a281} | FOLDERID_SEARCH_MAPI | | Microsoft Office Outlook (MAPI) | |
| {9b74b6a3-0dfd-4f11-9e78-5f7800f2e772} | FOLDERID_HomeGroupCurrentUser | | User's name (%USERNAME%) | |
| {9e3995ab-1f9c-4f13-b827-48b24b6c7174} | FOLDERID_UserPinned | | User Pinned | %APPDATA%\Microsoft\Internet Explorer\Quick Launch\User Pinned |
| {9e52ab10-f80d-49df-acb8-4330f5687855} | FOLDERID_CDBurning | CSIDL_CDBURN_AREA | Temporary Burn Folder (CD Burning) | %LOCALAPPDATA%\Microsoft\Windows\Burn\Burn |
| {a302545d-deff-464b-abe8-61c8648d939b} | FOLDERID_UsersLibraries | | Libraries | |
| {a305ce99-f527-492b-8b1a-7e76fa98d6e4} | FOLDERID_AppUpdates | | Installed Updates (Application Updates) | |
| {a3918781-e5f2-4890-b3d9-a7e54332328c} | FOLDERID_ApplicationShortcuts | | Application Shortcuts | %LOCALAPPDATA%\Microsoft\Windows\Application Shortcuts |
| {a4115719-d62e-491d-aa7c-e74b8be3b067} | FOLDERID_CommonStartMenu | CSIDL_COMMON_STARTMENU | (Common) Start Menu | %ALLUSERSPROFILE%\Microsoft\Windows\Start Menu |
| {a520a1a4-1780-4ff6-bd18-167343c5af16} | FOLDERID_LocalAppDataLow | | Local Application Data Low (Local Low) | %USERPROFILE%\AppData\LocalLow |
| {a52bba46-e9e1-435f-b3d9-28daa648c0f6} | FOLDERID_SkyDrive | | One Drive | %USERPROFILE%\OneDrive |
| {a63293e8-664e-48db-a079-df759e0509f7} | FOLDERID_Templates | CSIDL_TEMPLATES | Templates | %APPDATA%\Microsoft\Windows\Templates |
| {a75d362e-50fc-4fb7-ac2c-a8beaa314493} | FOLDERID_SidebarParts | | Gadgets (Sidebar Parts) | %LOCALAPPDATA%\Microsoft\Windows Sidebar\Gadgets |
| {a77f5d77-2e2b-44c3-a6a2-aba601054a51} | FOLDERID_Programs | CSIDL_PROGRAMS | Programs | %APPDATA%\Microsoft\Windows\Start Menu\Programs |
| {a990ae9f-a03b-4e80-94bc-9912d7504104} | FOLDERID_PicturesLibrary | | Pictures | %APPDATA%\Microsoft\Windows\Libraries\Pictures.library-ms |
| {aaa8d5a5-f1d6-4259-baa8-78e7ef60835e} | FOLDERID_RoamedTileImages | | Roamed Tile Images | %LOCALAPPDATA%\Microsoft\Windows\RoamedTileImages |
| {ab5fb87b-7ce2-4f83-915d-550846c9537b} | FOLDERID_CameraRoll | | Camera Roll | %USERPROFILE%\Pictures\Camera Roll |
| {ae50c081-ebd2-438a-8655-8a092e34987a} | FOLDERID_Recent | CSIDL_RECENT | Recent (Recent Items) | %APPDATA%\Microsoft\Windows\Recent |
| {b250c668-f57d-4ee1-a63c-290ee7d1aa1f} | FOLDERID_SampleMusic | | Sample Music | %PUBLIC%\Music\Sample Music |
| {b4bfcc3a-db2c-424c-b029-7fe99a87c641} | FOLDERID_Desktop | CSIDL_DESKTOP, CSIDL_DESKTOPDIRECTORY | Desktop | %USERPROFILE%\Desktop |
| {b6ebfb86-6907-413c-9af7-4fc2abf07cc5} | FOLDERID_PublicPictures | CSIDL_COMMON_PICTURES | Public Pictures (Common Pictures) | %PUBLIC%\Pictures |
| {b7534046-3ecb-4c18-be4e-64cd4cb7d6ac} | FOLDERID_RecycleBinFolder | CSIDL_BITBUCKET | Recycle Bin (Bit Bucket) | |
| {b7bede81-df94-4682-a7d8-57a52620b86f} | FOLDERID_Screenshots | | Screenshots | %USERPROFILE%\Pictures\Screenshots |
| {b94237e7-57ac-4347-9151-b08c6c32d1f7} | FOLDERID_CommonTemplates | CSIDL_COMMON_TEMPLATES | (Common) Templates | %ALLUSERSPROFILE%\Microsoft\Windows\Templates |
| {b97d20bb-f46a-4c97-ba10-5e3608430854} | FOLDERID_Startup | CSIDL_STARTUP, CSIDL_ALTSTARTUP | Startup | %APPDATA%\Microsoft\Windows\Start Menu\Programs\StartUp |
| {bcb5256f-79f6-4cee-b725-dc34e402fd46} | FOLDERID_ImplicitAppShortcuts | | Implicit Application Shortcuts | %APPDATA%\Microsoft\Internet Explorer\Quick Launch\User Pinned\ImplicitAppShortcuts |
| {bcbd3057-ca5c-4622-b42d-bc56db0ae516} | FOLDERID_UserProgramFilesCommon | | Programs | %LOCALAPPDATA%\Programs\Common |
| {bd85e001-112e-431e-983b-7b15ac09fff1} | FOLDERID_RecordedTV | | Recorded TV | |
| {bfb9d5e0-c6a9-404c-b2b2-ae6db6af4968} | FOLDERID_Links | | Links | %USERPROFILE%\Links |
| {c1bae2d0-10df-4334-bedd-7aa20b227a9d} | FOLDERID_CommonOEMLinks | CSIDL_COMMON_OEM_LINKS | (Common) OEM Links | %ALLUSERSPROFILE%\OEM Links |
| {c4900540-2379-4c75-844b-64e6faf8716b} | FOLDERID_SamplePictures | | Sample Pictures | %PUBLIC%\Pictures\Sample Pictures |
| {c4aa340d-f20f-4863-afef-f87ef2e6ba25} | FOLDERID_PublicDesktop | CSIDL_COMMON_DESKTOPDIRECTORY | Public Desktop (Common Desktop) | %PUBLIC%\Desktop |
| {c5abbf53-e17f-4121-8900-86626fc2c973} | FOLDERID_NetHood | CSIDL_NETHOOD | Network Shortcuts (NetHood) | %APPDATA%\Microsoft\Windows\Network Shortcuts |
| {c870044b-f49e-4126-a9c3-b52a1ff411e8} | FOLDERID_Ringtones | | Ringtones | %LOCALAPPDATA%\Microsoft\Windows\Ringtones |
| {cac52c1a-b53d-4edc-92d7-6b2e8ac19434} | FOLDERID_Games | | Games | |
| {d0384e7d-bac3-4797-8f14-cba229b392b5} | FOLDERID_CommonAdminTools | CSIDL_COMMON_ADMINTOOLS | (Common) Administrative Tools | %ALLUSERSPROFILE%\Microsoft\Windows\Start Menu\Programs\Administrative Tools |
| {d20beec4-5ca8-4905-ae3b-bf251ea09b53} | FOLDERID_NetworkFolder | CSIDL_NETWORK, CSIDL_COMPUTERSNEARME | Network (Places) | |
| {d65231b0-b2f1-4857-a4ce-a8e7c6ea7d27} | FOLDERID_SystemX86 | CSIDL_SYSTEMX86 | System32 (x86) | %WINDIR%\system32 |
| {d9dc8a3b-b784-432e-a781-5a1130a75963} | FOLDERID_History | CSIDL_HISTORY | History | %LOCALAPPDATA%\Microsoft\Windows\History |
| {de61d971-5ebc-4f02-a3a9-6c82895e5c04} | FOLDERID_AddNewPrograms | | Add New Programs (Get Programs) | |
| {de92c1c7-837f-4f69-a3bb-86e631204a23} | FOLDERID_Playlists | | Playlists | %USERPROFILE%\Music\Playlists |
| {de974d24-d9c6-4d3e-bf91-f4455120b917} | FOLDERID_ProgramFilesCommonX86 | CSIDL_PROGRAM_FILES_COMMONX86 | Common Files (x86) | %PROGRAMFILES%\Common Files |
| {debf2536-e1a8-4c59-b6a2-414586476aea} | FOLDERID_PublicGameTasks | | Game Explorer (Public Game Tasks) | %ALLUSERSPROFILE%\Microsoft\Windows\GameExplorer |
| {df7266ac-9274-4867-8d55-3bd661de872d} | FOLDERID_ChangeRemovePrograms | | Programs and Features (Change and Remove Programs) | |
| {dfdf76a2-c82a-4d63-906a-5644ac457385} | FOLDERID_Public | | Public | %PUBLIC%, %SYSTEMDRIVE%\Users\Public |
| {e555ab60-153b-4d17-9f04-a5fe99fc15ec} | FOLDERID_PublicRingtones | | Ringtones | %ALLUSERSPROFILE%\Microsoft\Windows\Ringtones |
| {ed4824af-dce4-45a8-81e2-fc7965083634} | FOLDERID_PublicDocuments | CSIDL_COMMON_DOCUMENTS | Public Documents (Common Documents) | %PUBLIC%\Documents |
| {ee32e446-31ca-4aba-814f-a5ebd2fd6d5e} | FOLDERID_SEARCH_CSC | | Offline Files (CSC) | |
| {f1b32785-6fba-4fcf-9d55-7b8e7f157091} | FOLDERID_LocalAppData | CSIDL_LOCAL_APPDATA | Local Application Data | %LOCALAPPDATA%, %USERPROFILE%\AppData\Local |
| {f38bf404-1d43-42f2-9305-67de0b28fc23} | FOLDERID_Windows | CSIDL_WINDOWS | Windows | %WINDIR% |
| {f3ce0f7c-4901-4acc-8648-d5d44b04ef8f} | FOLDERID_UsersFiles | | User's Files | |
| {f7f1ed05-9f6d-47a2-aaae-29d317c6f066} | FOLDERID_ProgramFilesCommon | CSIDL_PROGRAM_FILES_COMMON | Common Files | %PROGRAMFILES%\Common Files |
| {fd228cb7-ae11-4ae3-864c-16f3910ab8fe} | FOLDERID_Fonts | CSIDL_FONTS | Fonts | %WINDIR%\Fonts |
| {fdd39ad0-238f-46af-adb4-6c85480369c7} | FOLDERID_Documents | CSIDL_MYDOCUMENTS, CSIDL_PERSONAL | Documents (Personal) | %USERPROFILE%\Documents |

Additional values obtained from the Registry key:
```
HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Explorer\FolderDescriptions
```

| **GUID** | **Identifier** | **Description** |
| --- | --- | --- |
| {10c07cd0-ef91-4567-b850-448b77cb37f9} | | DpapiKeys |
| {54eed2e0-e7ca-4fdb-9148-0f4247291cfa} | | SystemCertificates |
| {915221fb-9efe-4bda-8fd7-f78dca774f87} | | CredentialManager |
| {b88f4daa-e7bd-49a9-b74d-02885a5dc765} | | CryptoKeys |

# Constant special item identifier list (CSIDL)
The Constant special item identifier list (CSIDL) seems to be related to the Shell Special Folder constant.

Values obtained from:
* MSDN
* ShlObj.h

| **Value** | **Identifier** | **Description** |
| --- | --- | --- |
| 0x0000 | CSIDL_DESKTOP | Desktop |
| 0x0001 | CSIDL_INTERNET | Internet Explorer (icon on desktop) |
| 0x0002 | CSIDL_PROGRAMS | Programs (Start Menu\Programs) |
| 0x0003 | CSIDL_CONTROLS | Control Panel (My Computer\Control Panel) |
| 0x0004 | CSIDL_PRINTERS | Printers (My Computer\Printers) |
| 0x0005 | CSIDL_MYDOCUMENTS <br> CSIDL_PERSONAL | My Documents |
| 0x0006 | CSIDL_FAVORITES | Favorites |
| 0x0007 | CSIDL_STARTUP | Start up (Start Menu\Programs\Startup) |
| 0x0008 | CSIDL_RECENT | Recent |
| 0x0009 | CSIDL_SENDTO | SendTo |
| 0x000a | CSIDL_BITBUCKET | Recycle Bin (Desktop\Recycle Bin) |
| 0x000b | CSIDL_STARTMENU | Start Menu |
| | | |
| 0x000d | CSIDL_MYMUSIC | My Music |
| 0x000e | CSIDL_MYVIDEO | My Video |
| | | |
| 0x0010 | CSIDL_DESKTOPDIRECTORY | Desktop |
| 0x0011 | CSIDL_DRIVES | My Computer |
| 0x0012 | CSIDL_NETWORK | Network Neighborhood (My Network Places) |
| 0x0013 | CSIDL_NETHOOD | Nethood |
| 0x0014 | CSIDL_FONTS | Windows\Fonts |
| 0x0015 | CSIDL_TEMPLATES | |
| 0x0016 | CSIDL_COMMON_STARTMENU | All Users\Start Menu |
| 0x0017 | CSIDL_COMMON_PROGRAMS | All Users\Start Menu\Programs |
| 0x0018 | CSIDL_COMMON_STARTUP | All Users\Startup |
| 0x0019 | CSIDL_COMMON_DESKTOPDIRECTORY | All Users\Desktop |
| 0x001a | CSIDL_APPDATA | Application Data |
| 0x001b | CSIDL_PRINTHOOD | PrintHood |
| 0x001c | CSIDL_LOCAL_APPDATA | Local Application Data (Local Settings\Application Data) |
| 0x001d | CSIDL_ALTSTARTUP | Non-localized Startup |
| 0x001e | CSIDL_COMMON_ALTSTARTUP | Non-localized Common Startup |
| 0x001f | CSIDL_COMMON_FAVORITES | |
| 0x0020 | CSIDL_INTERNET_CACHE | |
| 0x0021 | CSIDL_COOKIES | |
| 0x0022 | CSIDL_HISTORY | |
| 0x0023 | CSIDL_COMMON_APPDATA | All Users\Application Data |
| 0x0024 | CSIDL_WINDOWS | GetWindowsDirectory() |
| 0x0025 | CSIDL_SYSTEM | GetSystemDirectory() |
| 0x0026 | CSIDL_PROGRAM_FILES | C:\Program Files |
| 0x0027 | CSIDL_MYPICTURES | C:\Program Files\My Pictures |
| 0x0028 | CSIDL_PROFILE | User Profile |
| 0x0029 | CSIDL_COOKIES | System (x86) (on RISC) |
| 0x002a | CSIDL_COOKIES | C:\Program Files (x86) (on RISC) |
| 0x002b | CSIDL_PROGRAM_FILES_COMMON | C:\Program Files\Common |
| 0x002c | CSIDL_PROGRAM_FILES_COMMONX86 | Program Files\Common (x86) (on RISC) |
| 0x002d | CSIDL_COMMON_TEMPLATES | All Users\Templates |
| 0x002e | CSIDL_COMMON_DOCUMENTS | All Users\Documents |
| 0x002f | CSIDL_COMMON_ADMINTOOLS | All Users\Start |
| 0x0030 | CSIDL_ADMINTOOLS | All Users\Start Menu\Programs\Administrative Tools |
| 0x0031 | CSIDL_CONNECTIONS | Network and Dial-up Connections |
| | | |
| 0x0035 | CSIDL_COMMON_MUSIC | All Users\My Music |
| 0x0036 | CSIDL_COMMON_PICTURES | All Users\My Pictures |
| 0x0037 | CSIDL_COMMON_VIDEO | All Users\My Video |
| 0x0038 | CSIDL_RESOURCES | Resources |
| 0x0039 | CSIDL_RESOURCES_LOCALIZED | Localized Resources |
| 0x003a | CSIDL_COMMON_OEM_LINKS | OEM specific Applications in All Users |
| 0x003b | CSIDL_CDBURN_AREA | Local Settings\Application Data\Microsoft\CD Burning |
| | | |
| 0x003d | CSIDL_COMPUTERSNEARME | Computers Near Me |

# Also See
* [FolderTypeIdentifiers Folder Type identifiers](https://github.com/libyal/libfwsi/wiki/Folder-Type-Identifiers)
* [ShellFolderIdentifiers Shell Folder identifiers](https://github.com/libyal/libfwsi/wiki/Shell-Folder-Identifiers)

# External Links
* [MSDN: Canonical Names of Control Panel Items](http://msdn.microsoft.com/en-us/library/ee330741%28VS.85%29.aspx]
* [MSDN: Known Folders](http://msdn.microsoft.com/en-us/library/bb776911%28v=VS.85%29.asp]
* [MSDN: CSIDL](http://msdn.microsoft.com/en-us/library/windows/desktop/bb762494(v=vs.85).aspx]
* [MSDN: KNOWNFOLDERID](http://msdn.microsoft.com/en-us/library/dd378457%28v=vs.85%29.aspx]
* [MSDN: SHGetSpecialFolderPath (Windows CE 5.0)](http://msdn.microsoft.com/en-us/library/aa453707.aspx]
* [MSDN: ShellSpecialFolderConstants enumeration](http://msdn.microsoft.com/en-us/library/bb774096(v=vs.85).aspx]
