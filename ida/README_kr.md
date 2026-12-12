# data_kr.yml

KR client (2026.11.25.0000.0000) port of `data.yml`.

Produced with the Ghidra version-tracking pipeline plus live verification against the running
KR client. Use it with `ffxiv_idarename.py` exactly like
`data.yml`, but for the KR executable only.

Contents: funcs 311 / class funcs 8,564 / vtbls 3,774 / globals 149.
Unresolved: every class that has a vtable in global data.yml now has one
here, with identical per-class entry counts (3,774 = global 3,774) and zero
base mismatches. Remaining gaps outside vtable coverage: 28 triage-suspect
function names in the manual queue, secondary tables with no global
counterpart entry (ConstantBuffer +0x38 at 0x14213EB50, CrossRealm secondary
0x14219B7A0, Singleton secondary 0x1422D8D68), unnamed agents (15,
live-confirmed addon-less), and Havok classes absent from both yml files.

2026-12-09 live harvest: all 509 entries of `AgentModule::_agents` were recovered from
their shadow (hooked) vtables; 36 missing agent vtables and 24 verified non-agent vtables
were added. Two queue entries (`SceneManager`, `ExtraSkeletonLoadResourceHandle`) are now
confirmed.

2026-12-12 live re-verification added two actionable leftovers whose live objects were
re-confirmed in the running client: `Common::Lua::LuaState` (`0x142174188`) and
`Common::Component::Excel::ExcelSheetWaiter` (`0x142442008`).

Same day, static ctor evidence resolved `Client::Game::Object::GameObject`
(`0x1421928F0`: its KR ctor LEAs it as the vptr store, and the run is exactly the
78 entries of the FCS VirtualTable) and the whole LuaActor family. The eleven
2-entry LuaActor-family tables sit back-to-back at `0x1421AE6C8`..`0x1421AE768`
with dtor-delete sizes 0x80,0x88,0x88,0x88,0x88,0x90,0x90,0x88,0x88,0x88,0x88,
identical in sequence to global, matching the FCS struct sizes; the live
LuaPc object (vptr `0x1421AE768`, LuaState* field at +0x78) confirms the order.
Two pairs in the run match the FCS `LuaCharacter`/`LuaNpc` structs (both 0x88)
but have no entry in either yml; their ctors/dtors are exact clones in both
binaries (normalized comparison similarity 1.000), so only TU order
(LuaActor -> LuaCharacter -> LuaNpc) supports the assignment and they stay
unnamed in the yml.

Also same day: a ctor-LEA sweep over every class whose KR vtbls were empty but
whose ctor is already labeled in KR yml. For each, the KR ctor must load the
candidate with `lea` + `mov [rcx], rax`; 39 classes had exactly one such target
whose .rdata run length equals the global run length, and in every case the
global ctor is instruction-identical except that it loads the documented global
EA. Those 39 (CameraBase, Kernel::Device, the Addon*/InfoProxy/Misc batch,
LuaThread, MacroDecoder, ...) are now filled, with bases mirrored from global.

A second pass paired labeled ctors between the binaries directly: disassemble
both ctors, normalize (RIP-relative targets and call targets erased), align with
SequenceMatcher, and take the KR lea target that aligns with the global lea
loading the documented EA. 67 more classes matched this way (mostly sim 1.0;
the five low scorers were checked by eye and are instruction-identical in the
ctor head). Includes the BGCollision Collider family, the Apricot instances,
the remaining Addon*/Misc modules, and ExcelPage. No EA is claimed twice.

A third pass paired *every* same-class labeled function (not just ctors) between
the binaries and kept lea alignments to the global EA: 6 more at sim 1.0
(DomanEnclaveManager, QuestCustomTodoManager, two ResourceHandles,
ObjectManager, SchedulerResourceManagement). The remaining empty classes have
no labeled function pair that loads their vtable in both binaries.

Fourth pass (same day): .rdata order alignment. Global and KR vtable order
agree for ~92% of mapped entries (266 inversions in 3,310). Between consecutive
mapped anchors whose order agrees, if the KR slot distance exactly equals the
global slot distance, segment boundaries from global spacings predict each
empty table's KR start; 267 such candidates also have a KR lea reference and a
code-pointer first entry (225 with fully clean segments). A delta<=8 variant
added 52 more, mostly the ResourceHandle/Factory 45/3 alternating sequence
whose chain is lea'd from ResourceManager::Initialize in order. Five further
candidates whose gaps were inexact were confirmed individually by ctor-shaped
lea stores (SpectatorSystem from Control::CreateSpectatorControl, NounKo from
its sibling-shaped ctor, GaijiFontdataResourceHandleFactory from the
Initialize registration sequence, Footprint/Raindrop Renderer). Live
cross-check: the JobGaugeManager instance's current-gauge vptr read live is
the already-mapped WhiteMageGauge EA, sitting at the exact 0x70 stride between
the Bard and Machinist candidates. 324 tables added this pass; no EA claimed
twice. (The JobListTaskPtrArray#1 and InfoProxyPageInterface candidates from
this pass were both resolved later - see the IDA pass below.)

IDA xref/decompile pass (same day, KR i64): dtor-reset patterns confirmed
LobbyRequestCallback (derived dtor resets [a1] to it after member dtors);
ctor sequences confirmed the QuestEffect handler grid (QuestEffectManager
ctor lea order aligned slot-for-slot with global: QuestStatusParam/FreeWork/
InventoryItem/Demiatma/PlayerLevel at grid slots 2/3/4/5/9), ExcelReloadEvent
+ LinkList<ExdModuleResourceHandle> (13/13 slot-exact window once the swapped
ExdModuleResourceHandle entries are paired by base), InfoProxyNoviceNetwork
(InfoModule.ctor alloc 0x28 = FCS Size, sequence position before
NoviceNetworkList), ContentInventoryItem (InventoryItem_ctor then vptr store),
ClearCallback (Hotbar.dtor base reset), HousingTerritory (Outdoor/Indoor
dtors reset to it; Outdoor->Indoor spacing matches global), and
MyGameLoginCallback (48-byte alloc site + dtor freeing 48, slot0 found by
pointer scan). Also fixed pre-existing index errors the audit exposed:
JobListTaskPtrArray missing its JobListInterface entry (found via ctor store
at 0x14210F3B8), JobListArgArray and ExdModuleResourceHandle entry order
swapped, ColliderMesh entry order scrambled, and the HousingObject family
were each shifted by one class in the ctor chain (primaries/secondaries
reassigned from the four ctor stores; base mismatches vs global now 0).
Rejected by IDA evidence: JobListTaskPtrArray#1 candidate (that slot is
unreferenced; the real missing entry was the Interface table at
`0x14210F3B8`). InfoProxyPageInterface was initially held out for the same
reason (zero xrefs), but later confirmed by entry-pattern identity with the
global table (purecall slots at identical positions over 16 slots, like the
Apricot listeners) and applied at `0x14219A9E0`. Unexplained live tables 0x14213EB50 (ConstantBuffer +0x38
subobject, lea'd in its ctor) and CrossRealm secondary 0x14219B7A0 have no
global counterpart entry and stay unfiled. Unnamed agents: all 15 have
AddonId 0 live (addon-less agents); only Agent225's vfuncs reference a
/beginnerchannelinvitation string.

IDA pass 2: SG Door/Rotation/Clock/Transform/MovePath controllers and
SoundPoint/PointLayoutInstance (InitAnimationHandlers + alloc-site lea
sequence aligned with global, exact spacings), FixedSpace (0x78 spacing chain
plus RegularAllocator.vf5 xrefs), BonePhysicsResourceHandle (ctor vptr store),
BlacklistManager (ctor sets instance global before final vptr store),
HelperInterface/BannerHelper/CurrencySettingHelper (exact 6-slot spacing
chain backward from TofuHelper; BannerHelper alloc 0x50 = FCS Size),
EventObject/AreaObject/GatheringPointObjectImplBase (EventObjectManager
Create* memset/GameObject_ctor/vptr-store patterns), Revive/LimitBreak/
TitleController/TitleList (UIState.ctor stores at FCS member offsets
0x1360/0x10C70/0x10C80/0x10C88 exactly), WeatherInterface (real 9-entry
dtor+8xpurecall table at 0x1421CB180 replaces the bogus 0x142588288 claim;
ServerWeather/Weather follow at +0x48 spacings with dtors resetting to it),
and the IpcChannel factory chain (PrimaryEntityFactory_LF Zone/Chat,
ChannelManagerBase from its ctor, NetBufferFactoryTmpl<ChatUp>, plus real
tables replacing 588-block claims for NetBufferFactoryInterface<ChatUp>,
Primary/TargetEntityFactoryClass<Chat>, ChannelManagerCoreTmpl<Chat> -
spacings 0x18/0x98 mirror the Zone chain exactly).

IDA pass 3: ChatClient::RaptureChannelManager (ctor pattern identical to
ZoneClient's: core-ctor call, vptr store at 0x14249C948, 624-byte connection
alloc), and AddonJobHud gauge pairs for AST0/BLM1/GFF0/GFF1/MNK0/NIN1v70/SMN0
(ctor stores at FCS DataPrevious/DataCurrent/GaugeStandard offsets).

IDA passes 4-7 (same day): ResourceHandle TU-order alignment (ControlPoint/
CameraShake/Fontdata/GaijiFontdata after BonamikLoad), Treasure/EventObject/
AreaObject/GatheringPointObjectImplBase via EventObjectManager Create*
patterns, QuestWork/LeveWork via forward-exact spacings + packet-handler lea
sites, Socket via ctor member store, ScenarioTextSheetWaiter via
ScenarioTextReader alloc site, ShellCommandSoundConfig/NameplateConfig via
RaptureShellModule alloc sites + exact spacings, ShopEventHandler proxies
(AgentProxy via live singleton vptr from StaticAddress sig scan; ProxyInterface
via ctor subobject store), Aetheryte via StandObjectManager.Update creation
sites, SQEX Sd controllers via ctor-shaped lea stores, StreamingManager +
JobSystem<StreamingManager> via ctor/dtor stores, SchedulerState via
CutSceneController dtor reset, ActionTimelineThread via CreateInstance
alloc/Thread_ctor/store, WeaponObject/ResourceName/BaseInstanceObject via
ctor stores and FCS size match, SG controllers + SoundPoint/PointLayoutInstance
via InitAnimationHandlers sequence alignment, FixedSpace via spacing chain,
BonePhysicsResourceHandle, BlacklistManager, helpers via spacing chain +
alloc sizes, Revive/LimitBreak/TitleController/TitleList via UIState.ctor
stores at exact FCS offsets, WeatherInterface/ServerWeather/Weather via
9-entry purecall pattern + dtor resets (replacing bogus 588-block claim),
IpcChannel factory chain via core-ctor alloc sites (Zone/Chat spacings
0x18/0x98 mirror), JobSystem<Apricot>::JobQueue + CullingGrid JobSystem via
ctor/array-destructor stores, ShellCommands via ctor store at
0x14218CA10, ControlPointData via PathLayoutInstance.SetProperties alloc +
ctor store (0x70 = FCS Size), Steam callback grid via SteamApi ctor/dtor
member offsets (0x4A0/0x4B0/0x4C0) on an exact 0x20 grid, Apricot listeners
via slot-for-slot purecall pattern matching against global tables,
ChangeEventInterface via purecall-slot1 scan + dtor calling
ConfigBase_UnregisterChangeEvent, Craft callbacks
(UICallbackBase/NormalCraft/AutoCraft) via dtor chain-link pattern
(slot6 of each = next slot0), CallbackSheetWaiter via ExcelSheetWaiter
alloc site, CBalanceSet via ShaderPackage.CreateShaderPackage alloc site,
CompletionCacheFunc via CompletionModule.vf1 stack-functor store,
NpcRepairCallback via its .data singleton referenced by
EventSceneModuleUsualImpl.NpcRepair (backward-exact spacing from
TalkCallback), FixedList/List<CoreSourceVoice/SubmixVoice> via consecutive
1-slot table grid after SeadObject.

Secondary-table parity (same day): the 28 net entries global lists but KR
lacked were resolved from KR ctor stores (PadDevice x2, EnvironmentManager,
JobListNoArg, RenderTargetManager, AtkAddonControl, UIModule x3,
PacketDispatcher, AgentHousingGuestBook, InstanceContentDirector,
Companion, CutsceneCharacter, CompletionModule x2, FaithReverb, Stringendo,
SimpleFilter, BattleChara, and MJILivelyActor, all typically the +416
CharacterData secondary or the +8/+16/+24 subobject stores), from dtor reset
sequences (ResourceManager DebugInterface/ResourceEventListener,
NetworkModulePacketReceiverCallback x2), and from ctor stores
(OutdoorObjectLayoutInstance HousingEventListener at +48). ExdEnvironment's
ResourceInterface entry was also corrected by 8 bytes (0x142174970 ->
0x142174968, it pointed mid-table). Result: 3,774 entries = global 3,774,
per-class counts identical, base mismatches 0. The suspected JobList gap at
0x14210F408 dissolved on inspection: it is the interior of the
JobListArgArray Interface table.

Unnamed agents follow-up: all 15 are addon-less (AddonId 0 confirmed live and
by call). Associations found via GetAgentByInternalId caller analysis and TU
neighborhoods: 288=ManeuversHud-related, 295=EurekaElementalHud-related,
311+291 and 329/330=Emj/TripleTriad TU, 349=JobHudNotice/LeveQuest,
398=chat-log/KTG-related, 400=KTG TU, 435=MJIBuildingMove TU,
144=Retainer TU, 225=beginner-chat TU (between AgentBeginnerChatList and
AgentBeginnerChatInvite), 259=PvPMap TU. Live Show() calls are not usable for
identification because the KR shadow-vtable hooks distort vcall results.
Identities remain unproven; addresses are in kr_agent_vtbl_discoveries.json.

Language enums: the CN slots at 4/5 and Korean at 6 were verified against
both binaries (identical language-index -> CRT-locale switch:
0=Japanese, 1=English, 2=German, 3=French, 4/5=Chinese, >=6 default) and
against the live KR client (SystemConfig Language config value = 6), so
SocialMemberLanguage/SelectedLanguages bit numbering (Korean = 6 / 1<<6)
matches QueuePackets.Language and the other Language enums.
