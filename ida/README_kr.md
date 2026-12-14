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

Previous-patch sweep (2026-12-12, extended same day to the full
`../korean` collection, representative latest build per patch version,
5.01-7.58): the language switch is byte-stable across the entire range
(lea order japanese/english/german/french/china,
`cmp edx, 5`, no korean/taiwanese strings), so the 4/5 China slots and the
>=6 default already exist in 5.01; Korean = 6 was never a language-helper case.
The LuaActor family (11 two-entry tables sharing slot1) exists in every
build with the same dtor-delete sizes (LuaActor 0x80, the two abstract
tables and most subclasses 0x88, LuaRetainer/LuaCompanion 0x90). In
5.4-7.05 the tables are split in .rdata (LuaActor + one abstract
adjacent, an 8-table run starting with the other abstract followed by
LuaEventNpc/LuaBattleNpc/LuaRetainer/LuaCompanion/LuaEventObject/
LuaHousingEventObject/LuaAetheryte in factory-branch order, LuaPc
separate; the run is 9 tables in 5.01-5.3); from 7.10 on they form one contiguous run
(`0x80,0x88,0x88,0x88,0x88,0x90,0x90,0x88,0x88,0x88,0x88`, KR 7.58 at
`0x1421AE6C8`, global at `0x1421BED60`). Cluster run-start EAs per KR
patch: 6.58 `0x141A51128`, 7.00 `0x141F33248`, 7.01 `0x141F32D98`,
7.05 `0x141F35680`, 7.10 `0x141FA1240`, 7.15 `0x141F9B240`,
7.20 `0x142067488`, 7.21 `0x142068F28`, 7.25 `0x142067348`,
7.35 `0x142071478`, 7.40 `0x1420D9A60`, 7.40hf `0x1420DC398`,
7.45 `0x1420DDCF8`, 7.45hf `0x1420DC098`, 7.50 `0x1421A2380` /
`0x1421A3590`. The two abstract tables' ctors/dtors are normalized-
identical in every patch (padding aside), derived ctors store the
LuaActor vptr then their own (skipping the intermediate), and neither
abstract is ever factory-instantiated (its only lea site is its own
ctor). Their positions correspond across both layouts (after LuaActor
<-> index 1; before LuaEventNpc <-> index 2), which strengthens but does
not prove the TU-order assignment LuaCharacter = first abstract,
LuaNpc = second; both stay unfiled in either yml. (Method note: .pdata
ranges in these builds are fragmented and unusable as function
boundaries; clusters were located by .rdata runs and ctor sites by
CC-padding walkback.)

Unnamed-agent patch history (same sweep; tables tracked across builds by
normalized slot-function head hashes, slots 0-7): present already in 6.58
are 225, 237, 287, 435 (and 259 by TU position, its slot0 being generic);
144 (two tables share its first-8 slot hashes in every build - live vptr
pick is `0x1421C2580`), and 291, 311, 329, 330 and 349 first appear at
7.00 (291 matches at its TU-consistent address from 7.00 on, best=3 until
the 7.20 codegen shift); 288 and 295 are absent through KR 7.25 and
present (8/8 slots) from KR 7.3 on - introduced exactly in 7.3; 400 is
absent through 7.45hotfix and present from 7.50; 398 is absent in the
7.51, 7.55, 7.56 and 7.57 representative builds and present only from
7.58 - introduced exactly in 7.58. From
7.20 onward most agents match all 8 fingerprint slots; before that,
codegen differences in slots 4-7 cause partial matches, so
pre-7.20 "absent" verdicts other than 288/295/400/398 (slot0-level
searches) are brackets, not proofs. Hash matching is unreliable before
6.4 (only slot0 matches for 225/259/287, nothing for the rest); for 225
the slot16 string "/beginnerchannelinvitation on" and its sole lea site
are present from 5.01, which bounds its handler code to <=5.01. No identity is proven by this;
first-appearance brackets only corroborate the TU associations above
(e.g. 288/295 arriving together in KR 7.3).

Patch-notes cross-check (2026-12-12): KR and global patch timing synced
from 7.5 (2026-04-28), so KR binary dates before that lag global by
~2 months. With the full binary set, 288/295 are now pinpointed to
KR 7.3 itself (absent in KR 7.25, 8/8-slot match in KR 7.3): global 7.3
brought the San d'Oria alliance raid, chat bubbles, a new CC arena and
treasure dungeon; none matches their TU associations (288 is referenced
only from PvP-team-TU functions, together with 311; 295 is dispatched
alongside EurekaElementalHud 292 and EurekaChainInfo 294 in one helper
and referenced from AgentEurekaElementalHud's ctor), so patch notes do
not name them. The KTG family is the exception: AgentKTGHud (397),
AgentKTGEnterDialogue (399), AgentKTGResult (401) and Unk400 all first
appear at KR 7.50, while 398 is still absent in the 7.51/7.55/7.56/7.57
representative builds and present from KR 7.58. KTG = Keybound Brawler
(Dalamud glossary), the Gold Saucer typing duty that launched
2026-10-28 (KR 7.58 exe builds start 2026-10-27; global patch numbering
calls it 7.57 content);
398's only callers are ProcessChatBoxEntry, AgentKTGHud's ctor TU and
InstanceContentCrucibleOfTheUnbroken::UseItem, matching the FCS comment
"deals with input for KTG". 398 was therefore introduced exactly in
KR 7.58, with the Keybound Brawler launch window,
as the KTG typing-input agent (hypothesis: AgentKTGInput; not filed,
global enum also remains Unk398).

Deep-history similarity pass (same day, 5.01/5.58/6.0/6.38 reps,
normalized-insn similarity on slots 0/2/3 instead of exact hashes):
225 (0.90 by 6.0, string handler already in 5.01), 237 and 259 (0.95-0.98
by 6.0; the two are not individually separable in 5.x, where both score
~0.72 against the same candidate tables) and 435 (0.82 by 6.0) are all
present well before their first exact-hash matches (6.4/6.58) - those
were code generation shifts, not introductions. 287 stays weaker
(0.61-0.64) and is only exact-hash confirmed from 6.4. A per-patch
migration table (language-switch function EA and Lua cluster EA/sizes
per version, 5.01-7.58) is kept in the local KR notes
(`global/kr_patch_history.md`, unversioned). The Kernel five-slot
family containing `0x14213E900` (six tables sharing slot0/slot1 head
hashes) already exists in 5.01; the specific E900 table remains
indistinguishable by slot hashes. TextService's KR size 0x20 is also
confirmed at KR 7.0 (scalar deleting dtor passes 0x20); pre-7.0 the
dtor hash differs and the size there is unverified.

Broad-history extracts (same full collection): PE linker version is
14.0 for all 5.01-6.58 reps and 14.29 from 7.0 on, marking the toolchain
epoch behind most codegen drift. The seven both-firing KR signatures
(see the KR sig-fix log) hit zero times in every 5.x/6.x rep and enter
staggered: IsInDifferentRegion/ExecuteMacro from 7.0, QueueRoulette/
SetGlobalTempEntity1 from 7.3 (also where the Lua dtor codegen hash
changes), HandleTofuConfirmationPacket/AtkResNode.IsVisible from 7.4,
AtkComponentDropDownList.VirtualTable from 7.5; all fire exactly once
from 7.5 through 7.58 on KR and on current global. Adjacent-patch
vtable chaining (7.58 -> 5.01, exact hash + collision-order + anchor-gap
interpolation) tracks 3602 classes at 7.58 down to 295 at 5.01, with
losses concentrated at the epoch boundaries above (largest: 7.2->7.15
-978, 7.0->6.58 -523, 7.5->7.45 -327); the full class x version EA table
is in the local KR notes (`global/kr_vtbl_migration.csv`). The same
sweeps on global binaries (5.0-7.58, 66 versions) give identical
language-switch and Lua-cluster eras, and TextService's KR/global size
split (0x20 vs 0x30) already exists at 7.0 in both regions. The global
migration chain (2347 classes, 297 surviving to 5.0) loses classes at
the same epoch boundaries as KR, and the global full signature matrix
tracks KR hit counts within ~10 patterns per version - signatures are
region-agnostic and driven by codegen epoch, not region. TextService's
size divergence is pinpointed: both regions pass 0x20 at 5.01/6.0/6.58
(similarity-matched tables), global slot0 already passes 0x30 at 7.0
while KR stays 0x20 through 7.58 - the -0x10 TextService difference
originates in global 7.0 growing the struct, not in a KR-side shift.
Deleting-dtor size series for the other two -0x10 structs: AtkModule
is KR+0x10-smaller in global at every sampled version from 5.01/5.0
through 7.58 (divergence predates 5.0), while RaptureAtkModule is
identical at 6.0 (0x28050) and global = KR+0x10 from 6.1 onward
(divergence origin: global 6.1 growth).

Correction (2026-12-12, deleting-size audit): comparing per-class
deleting-dtor sizes between KR and global exposed a systematic
misassignment in the InstanceContent factory family. The KR factory
dispatch (content id -> case -> ctor -> primary vtable) is identical
in structure to global's, with alloc sizes matching at all 447 ids,
but KR .rdata order for this family differs from global's, so the
order-alignment assignment behind this file had permuted identities:
e.g. the table filed as InstanceContentDungeonAery is constructed for
a different content id, and the true Aery table was filed as
InstanceContentRaidAlexanderSon004. 218 primary vtables across 234
factory-family classes have been reassigned by dispatch-id /
factory-case correspondence (BeginnerTrainingExercise and the
GuildOrder/RivalWing director swaps resolved via ctor store
patterns); all 234 now match global deleting sizes, with zero
duplicate primaries and entry counts unchanged (3774).

Update (2026-12-12, full re-audit): the same order-alignment
permutation was confirmed and fixed outside the InstanceContent
factory - PublicContent (9 primaries, incl. the previously unfiled
0x1421bda08 table), AddonJobHud wrappers (32), the
AddonJobHudGLA/AddonMainCommandInterface/AddonChild 3-cycle swap,
AetherflowSMNGaugeSimple, NormalCraftCallback, ExcelSheetWaiter
(ctor hashes 3/3), LobbyClientModule/MyGameLoginCallback
(-0x10 table-start errors), AutoCraftCallback,
MassivePcContentCosmicExploration2, and 16 further simple-addon /
EventHandler classes (GroupPoseEventHandler, ArmouryNoteBook,
Banka/SharlayanCraftworksSupply, ChocoboRace/HousingPadGuide and
MJIPadGuide/QTEScreenInfo and GoldSaucerGameReadyBase/
TargetInfoBase swap pairs, FgsScreenEliminated/Qualified,
LobbyGetCharaInfo, MiragePrismDialogBase, QTEInterface,
RatingViewer) - assignments made by deleting-size + ctor
normalized-hash + extended-slot matching against the global
counterparts. Post-fix full audit (3564 common classes): only 5
deleting-size differences remain, all verified genuine KR layout
divergences - TextService (0x20 vs 0x30), RaptureAtkModule and
UIModule (-0x10), AtkModule (-0x10), AtkComponentTextInput (-8;
identity confirmed by 24/25 named-function hash matches). Zero
duplicate primaries; 3774 entries unchanged throughout.

Further audits (2026-12-13): all 149 globals EAs verified KR-specific
(47 were GL-mirrored copies; fixed via StaticAddress resolves,
rip-ref sequence alignment in hash-matched counterpart functions,
and content/neighbor-delta proofs - zero identical EAs remain).
Ctor-hash audit (1927 classes) and named-function audit (8564
funcs, 8252 exact) found no further permutations except four
slot-audit outliers, since fixed: UICallbackBase<CraftEventHandler>
(table start -0x10), JobQueue (one slot late), ChannelManagerTmpl_LF
and ContentInterface (previously unfiled true tables). Agent398's
identity remains unresolved (GL/KR both unnamed; factory sequence
places it between AgentKTGHud and AgentKTGEnterDialogue). The KR
IDA database has been refreshed from this file.

Clone-group audit (2026-12-15): classes whose slot sequence, deleting
size and constructor hash are all identical cannot be separated by
code fingerprints, but their construction-site context can. Comparing
the instruction context around each vtable store in the constructing
function between regions found one remaining swap - PublicContent
SouthernFront/Zadnor (both 80 identical slots, deleting size 0x3200;
factory context similarity 1.000 for the crossed pairing and factory
alloc sizes 0x3200/0x3208 cross-match) - now fixed. All 10 clone
groups in this file are consistent. The reusable pipeline (remap for
a new patch, KR-vs-global audit, agent id audit, clone-group
resolution) lives outside the repo in ..\krport.
Era-specific upstream `data.yml` snapshots (git history from 5.45 on)
confirm the counts differ by era - 510 classes at 5.58/6.0 (partial
ymls), 2006 at 6.58, 2115 at 7.0, 3139 at 7.35, 3564 current - mixing
genuine additions with FCS discovery completeness and renames
(86 era-only names at 6.58). Build-matched era ymls validate the
global chain at 94-99% EA agreement; mismatched builds score ~0%
because hotfix relinks shift every EA, so era comparisons must match
the exe build date in the yml `version:` header. The full era timeline
(data.yml exists from 5.45 on; class counts 310 at 5.45 rising to 3564
at 7.58, with jumps at 6.21/6.51/6.58/7.3 that are mostly FCS discovery
completeness) is in the local KR notes. Same-version KR/global string
sets are ~99% identical; differences are extraction-boundary variants,
with no KR-only content strings beyond /pvpteam at 6.58. Distinct printable
strings (>=8 chars) per major rep: 5.01=15688, 6.0=16407, 7.0=18770,
7.58=20176. Byte-pattern searches for the AtkModule/RaptureAtkModule
-0x10 layout divergence gave no discriminating signal; its origin
patch remains undetermined. Per-version tables are in the local KR
notes (`global/kr_patch_history.md`).

All-class coverage (deep pass): matching current-KR classes' slot0+slot1
head hashes against each representative patch gives a stepwise curve -
~11% across 5.x, 13% at 5.5, 15% through 6.0-6.38, 18% at 6.4-6.58, 35% at
7.0, 38% at 7.1, 68% at 7.2, 80% at 7.3, 93% at 7.4, 99% at 7.5, 100% at
7.58 - i.e. per-area codegen/PGO epochs at 5.5, 6.0, 6.4, 7.0, 7.1, 7.2,
7.3, 7.4, 7.5 on top of the 7.0 linker change. Of 549 agent fingerprints
(534 named + 15 unnamed), exact-hash first matches accumulate as 15 by
6.4, 150 by 7.0, 333 by 7.2, 488 by 7.3, 515 by 7.4, 537 by 7.5, 547 by
7.58; most epoch-boundary jumps are codegen unlocks, not introductions
(the separately verified introductions remain 288/295 at KR 7.3, the KTG
family at KR 7.5, and 398 at KR 7.58). Per-rep string diffs (5.01-7.58)
show the usual hotfix churn (~100 strings) vs major-patch additions
(~1000), with spikes at 7.0 (+6836, Dawntrail graphics) and 7.3
(+2543, coinciding with the codegen hash change); the only new
`/command` strings after 5.01 are the DC-travel commands at 6.0, and
the KTG screen-text strings (_KTGStart/_KTGGameover/_KTGWave/...)
cluster at 7.56-7.58, matching Agent398's appearance. A full signature
matrix (all 2,413 extracted FCS patterns x every KR rep + global
current) shows unique-hit counts rising stepwise (694 at 5.01, 979 at
6.58, 1633 at 7.0, 2197 at 7.3, 2385 at 7.5, 2408 at 7.58 = global), and
 - importantly - zero patterns that fire on global-current but not on
KR 7.58: the only two zero patterns are commented-out attributes in
ExcelRowDescriptor.cs. Three short E8 patterns are multi-hit on both
binaries (AtkServer/Telepo/InventoryItem), and the only patterns first
firing at 7.58 are the new XBM agents' signatures.

Notifier-family leftover `0x14213E900` resolved cross-binary: it is the
primary table (secondary at +0x20, `0x14213E928`) of a 0x98-byte Kernel
Resource subclass whose ctor (`0x14021DDD0`, sole lea site for both
tables) is called by two DeviceDX11-area factory functions allocating
0x98 bytes; the table sits between ComputeShader and VertexBuffer in
both binaries, and all six leading slot functions are normalized-
identical to the global table at `0x142150670` (also unfiled in global
data.yml), so it is the same unnamed-in-both class, not a KR-only
secondary. It stays unfiled to preserve global index parity.
