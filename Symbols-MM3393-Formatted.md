```
 <module>:
 	<unknown>:
 		0x401000	__setargv
 		0x401010	void ProgressRect(int,int,int,int,unsigned int)
 		0x4010F0	void ProgressCB(char const *,int)
 		0x4011E0	int Main(void)
 		0x401690	void InitDirectDraw(void)
 		0x4016D0	void MainPhase(bool,int)
 		0x401A00	void GameLoop(bool)
 		0x401AA0	void BeginPhase(bool)
 		0x401DD0	void GetLoadScreenName(char const *)
 		0x401E70	void InitAudioManager(bool)
 		0x401FC0	void EndPhase(void)
 		0x4020C0	void KillAudioManager(void)
 		0x4020F0	void RestoreFocus(void)
 		0x402180	void CreateGameMutex(char const *)
 		0x4021D0	void CheckGlobalMemory(void)
 		0x402250	void CheckDiskSpace(void)
 		0x4022B0	int ExceptMain(void)
 		0x402340	void ArchInit(int,char * *)
 		0x402350	void ageProcessEvents(void)
 		0x402360	_main
 		0x4025D0	nullsub_267
 		0x4025E0	nullsub_268
 		0x4025F0	nullsub_269
 		0x402600	void __stdcall `vector constructor iterator'(void *,unsigned int,int,void (__thiscall*)(void *))
 		0x402630	void ageDebug(int,char const *,...)
 		0x402640	ImmDestroyContext
 		0x402646	ImmAssociateContext
 		0x40264C	ImmGetContext
 		0x402652	GetSystemDefaultLangID
 		0x402658	WaitForSingleObject
 		0x40265E	CreateMutexA
 		0x402664	GlobalMemoryStatus
 		0x40266A	GetDiskFreeSpaceA
 		0x402670	OutputDebugStringA
 		0x402676	GetProcAddress
 		0x40267C	LoadLibraryA
 		0x402682	MessageBoxA
 		0x402688	EnumDisplaySettingsA
 		0x40268E	SetFocus
 		0x402694	ChangeDisplaySettingsA
 		0x40269A	ShellExecuteA
 		0x4026A0	bool FirstRunEula(void)
 		0x402780	void ebolaPlayMovie(char *)
 		0x4029E0	public: mmGameManager::mmGameManager(void)
 		0x402E30	public: virtual void mmGameManager::Reset(void)
 		0x402E40	public: virtual mmGameManager::~mmGameManager(void)
 		0x402FA0	public: void mmGameManager::BeDone(void)
 		0x402FB0	public: void mmGameManager::ForcePopupUI(void)
 		0x402FE0	public: void mmGameManager::ForceReplayUI(void)
 		0x403000	public: virtual void mmGameManager::Update(void)
 		0x4031D0	public: virtual void mmGameManager::Cull(void)
 		0x403300	public: virtual void * mmGameManager::`scalar deleting destructor'(unsigned int)
 		0x403330	public: virtual void asNode::FileIO(class datParser &)
 		0x403340	public: virtual void asNode::AfterLoad(void)
 		0x403350	public: virtual void asNode::BeforeSave(void)
 		0x403360	public: virtual char * asNode::GetClassNameA(void)
 		0x403370	public: void * phSleep::`vector deleting destructor'(unsigned int)
 		0x4033D0	public: mmPlayer::mmPlayer(void)
 		0x403800	public: virtual mmPlayer::~mmPlayer(void)
 		0x403990	public: virtual void mmPlayer::BeforeSave(void)
 		0x4039A0	public: virtual void mmPlayer::AfterLoad(void)
 		0x4039B0	public: void mmPlayer::ReInit(char *)
 		0x403B20	public: void mmPlayer::Init(char *,char *,class mmGame *)
 		0x4040B0	private: void mmPlayer::InitSpeechAudio(char *)
 		0x404200	public: void mmPlayer::SetGameCallback(class datCallback)
 		0x404220	public: void mmPlayer::ImpactCallback(void *,void *)
 		0x404250	public: void mmPlayer::SetPreRaceCam(void)
 		0x404350	public: void mmPlayer::SetPostRaceCam(void)
 		0x404460	public: void mmPlayer::SetMPPostCam(class Matrix34 *,float)
 		0x404550	public: int mmPlayer::IsPOV(void)
 		0x404580	public: void mmPlayer::SetWideFOV(int)
 		0x4046B0	protected: int mmPlayer::GetNextCycleCamIndex(void)
 		0x4046D0	protected: int mmPlayer::GetNextCycleXCamIndex(void)
 		0x4046F0	protected: int mmPlayer::GetCurrentGameCamIndex(void)
 		0x404700	protected: int mmPlayer::GetCurrentXCamIndex(void)
 		0x404710	protected: void mmPlayer::SetCamera(int,int)
 		0x404890	protected: void mmPlayer::GetCamera(int &,int &)
 		0x4048E0	private: class camCarCS * mmPlayer::GetCurrentCameraPtr(void)
 		0x404920	public: void mmPlayer::UpdateHOG(void)
 		0x404A60	public: virtual void mmPlayer::Reset(void)
 		0x404BE0	public: void mmPlayer::ResetFF(void)
 		0x404C50	public: void mmPlayer::SetSteering(float)
 		0x404C70	float playerFilterSteering(float)
 		0x404C90	public: float mmPlayer::FilterSteering(float)
 		0x405340	public: void mmPlayer::UpdateFF(void)
 		0x405760	public: virtual void mmPlayer::Update(void)
 		0x4060D0	public: void mmPlayer::SetCamInterest(class phInertialCS *)
 		0x406140	public: int mmPlayer::IsMaxDamaged(void)
 		0x406160	public: void mmPlayer::EnableRegen(int)
 		0x406180	public: void mmPlayer::ResetDamage(void)
 		0x4061A0	public: void mmPlayer::UpdateRegen(void)
 		0x406240	public: void mmPlayer::FFImpactCallback(float)
 		0x406320	public: virtual void mmPlayer::FileIO(class datParser &)
 		0x4067D0	public: virtual void * mmPlayer::`scalar deleting destructor'(unsigned int)
 		0x406800	public: virtual camPolarCS::~camPolarCS(void)
 		0x406810	public: virtual camAICS::~camAICS(void)
 		0x406820	public: virtual camPointCS::~camPointCS(void)
 		0x406830	public: virtual camPreCS::~camPreCS(void)
 		0x406840	public: virtual camPostCS::~camPostCS(void)
 		0x406850	public: void datParser::AddValue(char const *,float *,class datCallback *)
 		0x406870	public: mmReplayManager::mmReplayManager(void)
 		0x406920	LogRandomCall
 		0x406930	public: virtual mmReplayManager::~mmReplayManager(void)
 		0x406990	public: virtual void mmReplayManager::Reset(void)
 		0x4069E0	public: virtual void mmReplayManager::Update(void)
 		0x406DF0	public: virtual void mmReplayManager::Cull(void)
 		0x406E00	private: void mmReplayManager::ProcessCam(void)
 		0x406E80	private: void mmReplayManager::StartReplay(void)
 		0x406EF0	public: void mmReplayManager::SetReplayDesc(char *)
 		0x406F30	public: int mmReplayManager::LoadReplayDesc(char *)
 		0x407000	public: void mmReplayManager::LoadReplay(char *)
 		0x407130	public: bool mmReplayManager::EndOfReplay(void)
 		0x407150	public: void mmReplayManager::SaveReplayDesc(char *)
 		0x4071E0	public: void mmReplayManager::SaveReplay(char *)
 		0x4072D0	public: float mmReplayManager::GetBrakes(void)
 		0x407300	public: float mmReplayManager::GetHandBrakes(void)
 		0x407330	public: float mmReplayManager::GetSteering(void)
 		0x407360	public: float mmReplayManager::GetThrottle(void)
 		0x407390	public: void mmReplayManager::GetData(int *,bool *)
 		0x4073D0	public: void mmReplayManager::SetData(int,bool)
 		0x407410	private: void mmReplayManager::GetReplayInfo(void)
 		0x4075A0	private: void mmReplayManager::SetReplayInfo(void)
 		0x407720	private: void mmReplayManager::WriteReplayInfo(class Stream *)
 		0x407920	private: void mmReplayManager::ReadReplayInfo(class Stream *)
 		0x407B10	public: virtual void * mmReplayManager::`scalar deleting destructor'(unsigned int)
 		0x407B40	public: virtual char * asNode::GetClassName(void)
 		0x407B50	int IsStock(char *)
 		0x407B80	void GetHostCars(class string &)
 		0x407C80	public: mmInterface::mmInterface(void)
 		0x409030	public: void mmInterface::InitPlayerInfo(void)
 		0x4094C0	public: virtual mmInterface::~mmInterface(void)
 		0x4095E0	public: void mmInterface::MessageCallback(void *,void *)
 		0x409D30	public: void mmInterface::MessageCallback2(void *,void *)
 		0x40A130	public: virtual void mmInterface::Reset(void)
 		0x40A140	public: void mmInterface::ShowMain(int)
 		0x40A4D0	private: void mmInterface::GetReplayDescCB(void)
 		0x40A590	public: void mmInterface::ShowLockedVehicleMessage(void)
 		0x40A5B0	public: void mmInterface::BeDone(void)
 		0x40A6C0	public: virtual void mmInterface::Update(void)
 		0x40C060	mmInterface_IsAutodialEnabled
 		0x40C0E0	private: void mmInterface::NetJoinCB(void)
 		0x40C140	private: void mmInterface::NetNameCB(void)
 		0x40C170	private: void mmInterface::JoinGame(void)
 		0x40C1B0	private: void mmInterface::JoinLobbyGame(void)
 		0x40C1D0	private: void mmInterface::JoinLAN(void)
 		0x40C260	private: int mmInterface::JoinSerial(void)
 		0x40C320	private: int mmInterface::JoinModem(void)
 		0x40C430	public: void mmInterface::UpdateLobby(void)
 		0x40CF90	public: void mmInterface::Switch(int,int)
 		0x40D460	public: void mmInterface::LobbySwitch(int,int)
 		0x40D7E0	private: void mmInterface::GetUnlockedCar(void)
 		0x40D830	private: void mmInterface::GetUnlockedColor(void)
 		0x40D840	private: void mmInterface::RequestProverb(void)
 		0x40D990	private: void mmInterface::LimitToHostCars(class string)
 		0x40DAE0	private: void mmInterface::PlayerRemoveCB(void)
 		0x40DB10	private: void mmInterface::PlayerRemove(char *)
 		0x40DD00	private: void mmInterface::PlayerCreateCB(void)
 		0x40DD50	private: int mmInterface::PlayerCreate(char *)
 		0x40DF30	private: void mmInterface::PlayerLoadCB(void)
 		0x40DF60	private: void mmInterface::PlayerGraphicsCB(void)
 		0x40DFE0	private: void mmInterface::PlayerLoad(char *)
 		0x40E120	private: void mmInterface::PlayerSwitchCityCB(void)
 		0x40E150	private: void mmInterface::PlayerSetState(void)
 		0x40E380	private: void mmInterface::CitySetupCB(void)
 		0x40E580	private: void mmInterface::GetTimeString(float,char *)
 		0x40E5E0	private: void mmInterface::GetScoreString(int,char *)
 		0x40E620	private: void mmInterface::GetRaceString(int,char *)
 		0x40E680	private: char * mmInterface::GetRaceName(enum dgGameMode,int,char *)
 		0x40E820	private: void mmInterface::HOFInitRecords(int,char *) throw( ?? )
 		0x40E8F0	private: void mmInterface::HOFCB(void)
 		0x40E920	private: void mmInterface::HOFFillRecords(char *)
 		0x40F3B0	private: void mmInterface::PlayerInitStats(char *)
 		0x40F460	private: void mmInterface::PlayerFillStats(void)
 		0x40F620	private: void mmInterface::PlayerFillRecords(char *)
 		0x40FAD0	private: void mmInterface::PlayerFillCrashRecords(char *)
 		0x40FBA0	private: void mmInterface::PlayerResolveScore(void)
 		0x40FE20	private: void mmInterface::PlayerResolveCars(void)
 		0x40FE80	private: void mmInterface::PlayerReadState(void)
 		0x40FEA0	private: void mmInterface::RefreshDriverList(void)
 		0x40FF50	private: void mmInterface::SetStateRace(int)
 		0x40FF60	private: void mmInterface::SetStateDefaults(void)
 		0x40FF80	private: void mmInterface::InitNetwork(void)
 		0x410090	public: void mmInterface::InitLobby(void)
 		0x4101B0	private: void mmInterface::InitProtocols(void)
 		0x4101D0	private: void mmInterface::ShowSessions(void)
 		0x4103A0	private: void mmInterface::ClearSessions(void)
 		0x4103C0	private: void mmInterface::RefreshSessions(void)
 		0x4103F0	private: int mmInterface::JoinSession(int)
 		0x4105D0	private: int mmInterface::JoinPasswordSession(int)
 		0x410750	private: bool mmInterface::MultiAllReady(void)
 		0x4107B0	private: void mmInterface::MultiStartGame(void)
 		0x4108B0	private: void mmInterface::MultiFillRoster(void)
 		0x410930	private: void mmInterface::SetHostProtocol(void)
 		0x4109D0	private: void mmInterface::SetProtocol(void)
 		0x410A90	private: int mmInterface::SetProtocol2(void)
 		0x410AE0	private: int mmInterface::CreatePlayer(int)
 		0x410D60	private: int mmInterface::GetHostPlayerData(struct mmPlayerInfo &)
 		0x410DB0	private: void mmInterface::GetUniquePlayerName(void)
 		0x410E90	private: void mmInterface::ChangePlayerData(int)
 		0x411160	private: void mmInterface::RefreshPlayers(void)
 		0x411420	private: void mmInterface::GetSessionData(struct NETSESSION_DESC)
 		0x411670	private: int mmInterface::CreateSession(void)
 		0x4117F0	private: void mmInterface::SetSessionData(struct NETSESSION_DESC *)
 		0x4119A0	private: void mmInterface::SetCRStateData(void)
 		0x411A10	private: int mmInterface::LobbyCreate(void)
 		0x411D80	private: void mmInterface::SendChatMessage(void *)
 		0x411E60	private: void mmInterface::SendMsg(int,int)
 		0x411E80	private: void mmInterface::SendStartMsg(void)
 		0x411EF0	private: void mmInterface::BootPlayerCB(void *,void *)
 		0x411F20	private: void mmInterface::SendBootMsg(unsigned long)
 		0x411F40	private: void mmInterface::SendReadyStatus(void)
 		0x411F70	private: void mmInterface::SendReadyReq(void)
 		0x411F90	private: void mmInterface::SendHostCars(unsigned long)
 		0x412010	public: void mmInterface::SetupArchiveTest(int &)
 		0x412280	private: void mmInterface::PlayUIMusic(void)
 		0x412340	private: void mmInterface::RefreshMe(void)
 		0x4124D0	public: virtual void * mmInterface::`vector deleting destructor'(unsigned int)
 		0x412500	public: void string::Init(int)
 		0x412550	public: mmGame::mmGame(void)
 		0x412710	public: virtual int mmGame::Init(void)
 		0x413210	protected: void mmGame::InitGizmos(void)
 		0x413370	protected: void mmGame::InitWeather(void)
 		0x4133F0	public: virtual void mmGame::InitOtherPlayers(void)
 		0x413520	public: void mmGame::CollideAIOpponents(void)
 		0x413650	public: virtual void mmGame::InitGameStrings(void)
 		0x413940	public: virtual mmGame::~mmGame(void)
 		0x413B70	protected: void mmGame::RespawnXYZ(class Vector3 &,float &,bool,bool,bool)
 		0x413D30	public: int mmGame::IsPopupEnabled(void)
 		0x413D40	public: virtual void mmGame::Reset(void)
 		0x413DF0	public: void mmGame::StartMusic(void)
 		0x413E90	public: virtual void mmGame::Update(void)
 		0x4141F0	public: void mmGame::UpdateDMusic(void)
 		0x414280	public: virtual void mmGame::DropThruCityHandler(void)
 		0x414290	public: virtual void mmGame::HitWaterHandler(void)
 		0x4142A0	public: bool mmGame::UpdateDebugInput(void)
 		0x4144A0	public: virtual void mmGame::UpdatePaused(void)
 		0x4145B0	public: void mmGame::UpdateHorn(bool)
 		0x414660	public: void mmGame::UpdateGameInput(void)
 		0x414A00	public: void mmGame::UpdateSteeringBrakes(void)
 		0x414BB0	public: void mmGame::SetIconsState(void)
 		0x414BD0	public: void mmGame::PlayerSetState(void)
 		0x414D30	public: virtual void mmGame::BeDone(int)
 		0x414E00	protected: int mmGame::CalculateRaceScore(int,int)
 		0x414E50	public: virtual void mmGame::SendChatMessage(char *)
 		0x414EC0	public: void mmGame::FarClipCB(void)
 		0x414EF0	public: void mmGame::SetLevelGraphics(void)
 		0x414F70	public: void mmGame::CycleCam(void)
 		0x414F80	public: int mmGame::NetHost(void)
 		0x414FA0	public: void mmGame::FindGroundPos(class Vector3 &,class Vector3 &)
 		0x4151F0	public: virtual void * mmGame::`scalar deleting destructor'(unsigned int)
 		0x415220	public: phIntersectionPoint::phIntersectionPoint(void)
 		0x415230	public: phIntersection::phIntersection(void)
 		0x415240	class gizSailboatMgr * init_gizmo_mgr(class mmGame *,char const *,char const *)
 		0x415400	class gizBridgeMgr * init_gizmo_mgr(class mmGame *,char const *,char const *)
 		0x4155C0	class gizTrainMgr * init_gizmo_mgr(class mmGame *,char const *,char const *)
 		0x415780	class gizFerryMgr * init_gizmo_mgr(class mmGame *,char const *,char const *)
 		0x415940	class gizParkedCarMgr * init_gizmo_mgr(class mmGame *,char const *,char const *)
 		0x415B00	public: mmSingleStunt::mmSingleStunt(void)
 		0x415BC0	public: virtual mmSingleStunt::~mmSingleStunt(void)
 		0x415C40	public: virtual int mmSingleStunt::Init(void)
 		0x415D40	public: virtual void mmSingleStunt::InitMyPlayer(void)
 		0x415DB0	public: virtual void mmSingleStunt::InitHUD(void)
 		0x416070	private: bool mmSingleStunt::LoadEventFile(char *)
 		0x416310	public: void mmSingleStunt::InitNewEvent(void)
 		0x416450	public: virtual void mmSingleStunt::InitGameObjects(void)
 		0x416720	public: virtual void mmSingleStunt::InitOtherPlayers(void)
 		0x416760	public: virtual void mmSingleStunt::Reset(void)
 		0x416820	public: void mmSingleStunt::EnableRacers(void)
 		0x416900	private: int mmSingleStunt::GetOpponentIndex(void)
 		0x416920	public: virtual void mmSingleStunt::HitWaterHandler(void)
 		0x416970	public: virtual void mmSingleStunt::Update(void)
 		0x416980	public: virtual void mmSingleStunt::UpdateGameInput(int)
 		0x416990	public: virtual void mmSingleStunt::UpdateGame(void)
 		0x416A50	private: void mmSingleStunt::UpdateEvade(void)
 		0x417030	private: void mmSingleStunt::UpdateAccel(void)
 		0x4174C0	private: void mmSingleStunt::UpdateJump(void)
 		0x417B10	private: void mmSingleStunt::UpdateChase(void)
 		0x4180F0	private: void mmSingleStunt::UpdateFrogger(void)
 		0x4187A0	private: void mmSingleStunt::UpdateCorner(void)
 		0x419010	private: void mmSingleStunt::UpdateBlitz(void)
 		0x4195F0	private: void mmSingleStunt::UpdateStop(void)
 		0x419C90	private: void mmSingleStunt::UpdateCollide(void)
 		0x41A130	private: bool mmSingleStunt::CheckTimeUp(void)
 		0x41A1B0	private: bool mmSingleStunt::CheckCopPursuit(void)
 		0x41A310	private: void mmSingleStunt::HUDMessage(int)
 		0x41A340	public: void mmSingleStunt::EventSoundCtrl(bool,int)
 		0x41A390	private: void mmSingleStunt::PlayTimerWarning(float)
 		0x41A460	public: virtual void mmSingleStunt::SwitchState(int)
 		0x41A470	private: bool mmSingleStunt::NextRaceAvailable(void)
 		0x41A490	public: virtual void mmSingleStunt::NextRace(void)
 		0x41A6F0	public: int mmSingleStunt::RegisterFinish(int)
 		0x41AA40	public: virtual void * mmSingleStunt::`vector deleting destructor'(unsigned int)
 		0x41AA70	public: mmPlayerRecord::mmPlayerRecord(class mmPlayerRecord const &)
 		0x41AAF0	public: virtual void * Base::`scalar deleting destructor'(unsigned int)
 		0x41AB20	public: virtual void * mmPlayerRecord::`scalar deleting destructor'(unsigned int)
 		0x41AB50	public: virtual void mmInfoBase::FileIO(class datParser &)
 		0x41AB60	public: virtual void * mmInfoBase::`scalar deleting destructor'(unsigned int)
 		0x41AB90	public: virtual mmInfoBase::~mmInfoBase(void)
 		0x41ABA0	public: virtual class mmWaypoints * mmGameSingle::GetWaypoints(void)
 		0x41ABC0	public: mmCCData::mmCCData(void)
 		0x41ABE0	public: mmCCData::~mmCCData(void)
 		0x41ABF0	public: virtual void mmSingleStunt::UpdateDebugKeyInput(int)
 		0x41AC00	public: mmSingleBlitz::mmSingleBlitz(void)
 		0x41AC70	public: virtual mmSingleBlitz::~mmSingleBlitz(void)
 		0x41AD30	public: virtual int mmSingleBlitz::Init(void)
 		0x41AE50	public: virtual void mmSingleBlitz::InitMyPlayer(void)
 		0x41AEC0	public: virtual void mmSingleBlitz::InitHUD(void)
 		0x41B0D0	public: virtual void mmSingleBlitz::InitGameObjects(void)
 		0x41B360	public: virtual void mmSingleBlitz::InitOtherPlayers(void)
 		0x41B370	public: virtual void mmSingleBlitz::Reset(void)
 		0x41B400	public: virtual void mmSingleBlitz::HitWaterHandler(void)
 		0x41B460	public: virtual void mmSingleBlitz::Update(void)
 		0x41B590	public: virtual void mmSingleBlitz::UpdateGameInput(int)
 		0x41B5D0	public: virtual void mmSingleBlitz::UpdateGame(void)
 		0x41BDB0	public: virtual void mmSingleBlitz::SwitchState(int)
 		0x41BDC0	private: int mmSingleBlitz::RegisterFinish(void)
 		0x41BFA0	private: void mmSingleBlitz::FinishMessage(int)
 		0x41BFD0	private: int mmSingleBlitz::ProgressCheck(int,int)
 		0x41C080	public: virtual void mmSingleBlitz::NextRace(void)
 		0x41C260	public: void mmSingleBlitz::PlayTimerWarning(float)
 		0x41C450	public: virtual void * mmSingleBlitz::`scalar deleting destructor'(unsigned int)
 		0x41C480	public: virtual void mmSingleBlitz::UpdateDebugKeyInput(int)
 		0x41C490	public: virtual class mmWaypoints * mmSingleBlitz::GetWaypoints(void)
 		0x41C4A0	public: mmSingleCircuit::mmSingleCircuit(void)
 		0x41C4E0	public: virtual mmSingleCircuit::~mmSingleCircuit(void)
 		0x41C590	public: virtual int mmSingleCircuit::Init(void)
 		0x41C6B0	public: virtual void mmSingleCircuit::InitMyPlayer(void)
 		0x41C720	public: virtual void mmSingleCircuit::InitHUD(void)
 		0x41C770	public: virtual void mmSingleCircuit::InitGameObjects(void)
 		0x41CA40	public: virtual void mmSingleCircuit::InitOtherPlayers(void)
 		0x41CA50	public: virtual void mmSingleCircuit::Reset(void)
 		0x41CAA0	public: virtual void mmSingleCircuit::HitWaterHandler(void)
 		0x41CB80	public: virtual void mmSingleCircuit::Update(void)
 		0x41CB90	public: virtual void mmSingleCircuit::UpdateGameInput(int)
 		0x41CBA0	public: void mmSingleCircuit::UpdateScore(void)
 		0x41CEE0	public: virtual void mmSingleCircuit::UpdateGame(void)
 		0x41D480	public: void mmSingleCircuit::UpdateOpponentStatus(void)
 		0x41D690	public: virtual void mmSingleCircuit::SwitchState(int)
 		0x41D6A0	private: void mmSingleCircuit::FinishMessage(int,int)
 		0x41D840	private: int mmSingleCircuit::RegisterLap(void)
 		0x41D8A0	private: int mmSingleCircuit::RegisterFinish(void)
 		0x41DB80	private: int mmSingleCircuit::ProgressCheck(int,int)
 		0x41DBC0	public: virtual void mmSingleCircuit::NextRace(void)
 		0x41DEE0	public: virtual void * mmSingleCircuit::`vector deleting destructor'(unsigned int)
 		0x41DF10	public: virtual void mmSingleCircuit::UpdateDebugKeyInput(int)
 		0x41DF20	public: virtual class mmWaypoints * mmSingleCircuit::GetWaypoints(void)
 		0x41DF30	public: mmSingleRace::mmSingleRace(void)
 		0x41DF60	public: virtual mmSingleRace::~mmSingleRace(void)
 		0x41E010	public: virtual int mmSingleRace::Init(void)
 		0x41E130	public: virtual void mmSingleRace::InitMyPlayer(void)
 		0x41E1A0	public: virtual void mmSingleRace::InitHUD(void)
 		0x41E200	public: virtual void mmSingleRace::InitGameObjects(void)
 		0x41E4E0	public: virtual void mmSingleRace::InitOtherPlayers(void)
 		0x41E4F0	public: virtual void mmSingleRace::Reset(void)
 		0x41E530	public: virtual void mmSingleRace::HitWaterHandler(void)
 		0x41E5A0	public: virtual void mmSingleRace::Update(void)
 		0x41E5B0	public: virtual void mmSingleRace::UpdateGameInput(int)
 		0x41E5F0	public: virtual void mmSingleRace::UpdateGame(void)
 		0x41EBA0	public: void mmSingleRace::UpdateOpponentStatus(void)
 		0x41EDB0	public: virtual void mmSingleRace::SwitchState(int)
 		0x41EDC0	public: void mmSingleRace::UpdateScore(void)
 		0x41F100	private: int mmSingleRace::NextRaceAvailable(void)
 		0x41F170	private: void mmSingleRace::FinishMessage(int,int)
 		0x41F310	private: int mmSingleRace::RegisterFinish(void)
 		0x41F590	private: int mmSingleRace::ProgressCheck(int,int)
 		0x41F600	public: virtual void mmSingleRace::NextRace(void)
 		0x41F940	public: virtual void * mmSingleRace::`scalar deleting destructor'(unsigned int)
 		0x41F970	public: virtual void mmSingleRace::UpdateDebugKeyInput(int)
 		0x41F980	public: virtual class mmWaypoints * mmSingleRace::GetWaypoints(void)
 		0x41F990	public: mmSingleRoam::mmSingleRoam(void)
 		0x41F9C0	public: virtual mmSingleRoam::~mmSingleRoam(void)
 		0x41FA30	public: virtual int mmSingleRoam::Init(void)
 		0x41FAA0	public: virtual void mmSingleRoam::InitMyPlayer(void)
 		0x41FB10	public: virtual void mmSingleRoam::InitHUD(void)
 		0x41FB40	public: virtual void mmSingleRoam::InitGameObjects(void)
 		0x41FC40	public: virtual void mmSingleRoam::InitOtherPlayers(void)
 		0x41FC90	public: virtual void mmSingleRoam::Reset(void)
 		0x41FCD0	public: virtual void mmSingleRoam::HitWaterHandler(void)
 		0x41FCE0	public: virtual void mmSingleRoam::Update(void)
 		0x41FCF0	public: virtual void mmSingleRoam::UpdateGameInput(int)
 		0x41FD00	public: virtual void mmSingleRoam::UpdateGame(void)
 		0x41FD90	public: virtual void mmSingleRoam::SwitchState(int)
 		0x41FDA0	public: virtual void mmSingleRoam::NextRace(void)
 		0x41FEE0	public: virtual void * mmSingleRoam::`scalar deleting destructor'(unsigned int)
 		0x41FF20	public: virtual void mmSingleRoam::UpdateDebugKeyInput(int)
 		0x41FF30	public: mmMultiBlitz::mmMultiBlitz(void)
 		0x41FF60	public: virtual mmMultiBlitz::~mmMultiBlitz(void)
 		0x420000	public: virtual int mmMultiBlitz::Init(void)
 		0x420130	public: virtual void mmMultiBlitz::InitMyPlayer(void)
 		0x4201A0	public: virtual void mmMultiBlitz::InitHUD(void)
 		0x420220	public: virtual void mmMultiBlitz::InitGameObjects(void)
 		0x4204B0	public: virtual void mmMultiBlitz::InitNetworkPlayers(void)
 		0x420880	public: virtual void mmMultiBlitz::Reset(void)
 		0x420940	public: virtual void mmMultiBlitz::UpdateGameInput(int)
 		0x420980	public: virtual void mmMultiBlitz::UpdateGame(void)
 		0x421250	public: virtual void mmMultiBlitz::SwitchState(int)
 		0x421260	public: virtual void mmMultiBlitz::SystemMessage(struct NETSYS_MSG *)
 		0x421370	public: virtual void mmMultiBlitz::GameMessage(struct NET_RCXHEAD *)
 		0x421930	public: void mmMultiBlitz::PlayTimerWarning(float)
 		0x421B40	public: virtual void * mmMultiBlitz::`scalar deleting destructor'(unsigned int)
 		0x421B70	public: virtual void mmGameMulti::NextRace(void)
 		0x421B80	public: virtual class mmWaypoints * mmMultiBlitz::GetWaypoints(void)
 		0x421B90	public: mmMultiCircuit::mmMultiCircuit(void)
 		0x421BC0	public: virtual mmMultiCircuit::~mmMultiCircuit(void)
 		0x421C60	public: virtual int mmMultiCircuit::Init(void)
 		0x421DD0	public: virtual void mmMultiCircuit::InitMyPlayer(void)
 		0x421E40	public: virtual void mmMultiCircuit::InitHUD(void)
 		0x421E90	public: virtual void mmMultiCircuit::InitGameObjects(void)
 		0x4220A0	public: virtual void mmMultiCircuit::InitNetworkPlayers(void)
 		0x422470	public: virtual void mmMultiCircuit::Reset(void)
 		0x422530	public: virtual void mmMultiCircuit::UpdateGameInput(int)
 		0x422570	public: virtual void mmMultiCircuit::UpdateGame(void)
 		0x422D90	public: virtual void mmMultiCircuit::SwitchState(int)
 		0x422DA0	public: virtual void mmMultiCircuit::UpdateDebugKeyInput(int)
 		0x422DB0	public: virtual void mmMultiCircuit::SystemMessage(struct NETSYS_MSG *)
 		0x422EC0	public: virtual void mmMultiCircuit::GameMessage(struct NET_RCXHEAD *)
 		0x4236A0	public: virtual class mmWaypoints * mmMultiCircuit::GetWaypoints(void)
 		0x4236E0	public: mmMultiCR::mmMultiCR(void)
 		0x4237C0	public: virtual mmMultiCR::~mmMultiCR(void)
 		0x423870	public: virtual int mmMultiCR::Init(void)
 		0x4239F0	public: virtual void mmMultiCR::InitMyPlayer(void)
 		0x423B00	public: virtual void mmMultiCR::InitHUD(void)
 		0x423C80	public: virtual void mmMultiCR::InitGameObjects(void)
 		0x424090	public: virtual void mmMultiCR::InitNetworkPlayers(void)
 		0x424440	public: virtual void mmMultiCR::Reset(void)
 		0x424640	public: int mmMultiCR::LoadSets(char *)
 		0x424880	public: int mmMultiCR::LoadCSV(char *)
 		0x424900	public: void mmMultiCR::ImpactCallback(void *,void *)
 		0x424A00	public: void mmMultiCR::FondleCarMass(class vehCar *,float)
 		0x424AD0	private: void mmMultiCR::GetNewSet(void)
 		0x424BF0	private: void mmMultiCR::GetRandomPoints(class Vector3 &,class Vector3 &,class Vector3 &)
 		0x424E20	private: int mmMultiCR::GetRandomIndex(void)
 		0x424E40	public: void mmMultiCR::ResetPositions(int)
 		0x424F70	private: int mmMultiCR::SelectTeams(void)
 		0x424F80	public: virtual void mmMultiCR::UpdateGameInput(int)
 		0x424F90	public: virtual void mmMultiCR::UpdateGame(void)
 		0x425390	public: virtual void mmMultiCR::SwitchState(int)
 		0x4253A0	public: virtual void mmMultiCR::HitWaterHandler(void)
 		0x425460	public: virtual void mmMultiCR::DropThruCityHandler(void)
 		0x425520	private: void mmMultiCR::StealGold(class vehCar *)
 		0x425560	private: void mmMultiCR::OppStealGold(int)
 		0x4255D0	private: void mmMultiCR::FindGround(class Vector3,class Vector3 &)
 		0x4256A0	private: void mmMultiCR::DropGold(class Vector3,int,int)
 		0x425830	private: void mmMultiCR::UpdateGold(void)
 		0x425A50	private: void mmMultiCR::UpdateHideout(void)
 		0x425BA0	private: void mmMultiCR::UpdateBank(void)
 		0x425CF0	private: void mmMultiCR::UpdateLimit(void)
 		0x425EE0	private: void mmMultiCR::FillResults(void)
 		0x4261B0	public: virtual void mmMultiCR::SystemMessage(struct NETSYS_MSG *)
 		0x426340	public: virtual void mmMultiCR::GameMessage(struct NET_RCXHEAD *)
 		0x426D10	private: void mmMultiCR::UpdateTimeWarning(void)
 		0x426E80	private: void mmMultiCR::DisplayTimeWarning(int)
 		0x426F10	private: void mmMultiCR::SendGameState(unsigned long)
 		0x426FF0	private: void mmMultiCR::SendSetup(unsigned long)
 		0x427000	private: void mmMultiCR::SendGoldDrop(class Vector3)
 		0x427040	private: void mmMultiCR::SendGoldAck(unsigned long)
 		0x427080	private: void mmMultiCR::SendGoldDeliver(void)
 		0x4270A0	private: void mmMultiCR::SendChangeSet(int)
 		0x427120	private: void mmMultiCR::SendLimitReached(int)
 		0x427150	private: void mmMultiCR::SendTimeWarning(int)
 		0x427180	private: void mmMultiCR::UpdateHUD(void)
 		0x4272A0	private: void mmMultiCR::Score(int)
 		0x4272D0	public: virtual void mmMultiCR::UpdateDebugKeyInput(int)
 		0x4272E0	private: void mmMultiCR::CycleInterest(int)
 		0x427340	public: void mmMultiCR::SendLobbyResults(unsigned long,int,int)
 		0x4274E0	public: virtual void * mmMultiCR::`scalar deleting destructor'(unsigned int)
 		0x427510	public: virtual class mmWaypoints * mmMultiCR::GetWaypoints(void)
 		0x427520	public: netScoreInfo::~netScoreInfo(void)
 		0x427530	public: mmMultiRoam::mmMultiRoam(void)
 		0x427560	public: virtual mmMultiRoam::~mmMultiRoam(void)
 		0x427600	public: virtual int mmMultiRoam::Init(void)
 		0x427700	public: virtual void mmMultiRoam::InitMyPlayer(void)
 		0x427770	public: virtual void mmMultiRoam::InitHUD(void)
 		0x4277A0	public: virtual void mmMultiRoam::InitGameObjects(void)
 		0x427880	public: virtual void mmMultiRoam::InitNetworkPlayers(void)
 		0x427C50	public: virtual void mmMultiRoam::Reset(void)
 		0x427CC0	public: virtual void mmMultiRoam::UpdateGameInput(int)
 		0x427CD0	public: virtual void mmMultiRoam::UpdateGame(void)
 		0x427EB0	public: virtual void mmMultiRoam::SwitchState(int)
 		0x427EC0	public: virtual void mmMultiRoam::SystemMessage(struct NETSYS_MSG *)
 		0x428050	public: virtual void mmMultiRoam::GameMessage(struct NET_RCXHEAD *)
 		0x428220	public: virtual void * mmMultiRoam::`scalar deleting destructor'(unsigned int)
 		0x428250	public: virtual class mmWaypoints * mmMultiRoam::GetWaypoints(void)
 		0x428260	public: mmMultiRace::mmMultiRace(void)
 		0x4282A0	public: virtual mmMultiRace::~mmMultiRace(void)
 		0x428340	public: virtual int mmMultiRace::Init(void)
 		0x428430	public: virtual void mmMultiRace::InitMyPlayer(void)
 		0x4284A0	public: virtual void mmMultiRace::InitHUD(void)
 		0x4284F0	public: virtual void mmMultiRace::InitGameObjects(void)
 		0x428700	public: virtual void mmMultiRace::InitNetworkPlayers(void)
 		0x428AD0	public: virtual void mmMultiRace::Reset(void)
 		0x428BA0	public: virtual void mmMultiRace::UpdateGameInput(int)
 		0x428BE0	public: virtual void mmMultiRace::UpdateGame(void)
 		0x429440	public: virtual void mmMultiRace::SwitchState(int)
 		0x429450	public: virtual void mmMultiRace::SystemMessage(struct NETSYS_MSG *)
 		0x429560	public: virtual void mmMultiRace::GameMessage(struct NET_RCXHEAD *)
 		0x429BE0	public: void mmMultiRace::SetTimeoutOn(void)
 		0x429C10	public: void mmMultiRace::SetTimeoutOff(void)
 		0x429D50	public: virtual void * mmMultiRace::`scalar deleting destructor'(unsigned int)
 		0x429D80	public: virtual class mmWaypoints * mmMultiRace::GetWaypoints(void)
 		0x429D90	public: mmPopup::mmPopup(class mmGame *,float,float,float,float)
 		0x42A270	public: virtual mmPopup::~mmPopup(void)
 		0x42A280	public: int mmPopup::IsEnabled(void)
 		0x42A290	public: void mmPopup::DisablePU(int)
 		0x42A320	public: void mmPopup::ProcessEscape(int)
 		0x42A400	public: void mmPopup::ProcessChat(void)
 		0x42A4B0	public: void mmPopup::ProcessKeymap(int)
 		0x42A5E0	public: void mmPopup::ShowResults(int)
 		0x42A6D0	public: void mmPopup::ShowRoster(void)
 		0x42A760	public: void mmPopup::ShowReplay(void)
 		0x42A7A0	public: void mmPopup::ForceRoster(void)
 		0x42A830	public: virtual void mmPopup::Update(void)
 		0x42B430	public: virtual void mmPopup::Reset(void)
 		0x42B450	public: char * mmPopup::GetComment(void)
 		0x42B460	public: void mmPopup::SetComment(char *)
 		0x42B480	public: void mmPopup::SaveReplay(void)
 		0x42B4F0	public: void mmPopup::Lock(void)
 		0x42B500	public: void mmPopup::Unlock(void)
 		0x42B510	public: void mmPopup::ChatCB(void)
 		0x42B570	public: void mmPopup::PlayPauseMusic(void)
 		0x42B5B0	public: void mmPopup::PlayReturnMusic(void)
 		0x42B720	public: virtual void * mmPopup::`scalar deleting destructor'(unsigned int)
 		0x42B750	public: mmMirror::mmMirror(void)
 		0x42B7A0	public: virtual mmMirror::~mmMirror(void)
 		0x42B7C0	public: void mmMirror::Init(void)
 		0x42B840	public: virtual void mmMirror::Reset(void)
 		0x42B8B0	public: virtual void mmMirror::Update(void)
 		0x42B8C0	public: virtual void mmMirror::Cull(void)
 		0x42B9E0	public: virtual void mmMirror::FileIO(class datParser &)
 		0x42BAB0	public: vehCar::vehCar(int)
 		0x42BCC0	public: virtual vehCar::~vehCar(void)
 		0x42BE10	public: void vehCar::Init(char const *,int,int,bool)
 		0x42C1D0	public: void vehCar::SetColliderID(int)
 		0x42C1E0	public: void vehCar::SetAudio(class vehCarAudioContainer *)
 		0x42C1F0	public: void vehCar::InitAudio(char const *,int)
 		0x42C290	public: void vehCar::SetInput(class vehInput *)
 		0x42C2A0	public: class vehInput * vehCar::GetInput(void)
 		0x42C2B0	public: void vehCar::SetDriver(class vehDriver *)
 		0x42C2C0	public: void vehCar::SetDrivable(int,int)
 		0x42C330	public: void vehCar::Reset(void)
 		0x42C450	public: void vehCar::ClearDamage(void)
 		0x42C480	public: virtual void vehCar::PreUpdate(void)
 		0x42C570	private: void vehCar::UpdateTrack(class lvlTrackManager &,class vehWheel const &)
 		0x42C5E0	public: void vehCar::DrawTracks(void)
 		0x42C690	public: virtual void vehCar::Update(void)
 		0x42C890	public: int vehCar::IsPlayer(void)
 		0x42C8B0	public: virtual void vehCar::PostUpdate(void)
 		0x42CA70	public: virtual class phInertialCS * vehCar::GetICS(void)
 		0x42CA80	public: virtual class lvlInstance * vehCar::GetInst(void)
 		0x42CA90	public: virtual bool vehCar::RequiresTerrainCollision(void)
 		0x42CBA0	public: virtual void * mmMirror::`scalar deleting destructor'(unsigned int)
 		0x42CBD0	public: virtual char * mmMirror::GetClassName(void)
 		0x42CBE0	public: virtual void dgPhysEntity::PreUpdate(void)
 		0x42CBF0	public: virtual class phCollider * dgPhysEntity::GetCollider(void)
 		0x42CC00	public: virtual void dgPhysEntity::DetachMe(void)
 		0x42CC10	public: virtual bool dgPhysEntity::RequiresTerrainCollision(void)
 		0x42CC20	public: virtual void dgPhysEntity::FirstImpactCallback(void)
 		0x42CC30	public: virtual void * vehCar::`scalar deleting destructor'(unsigned int)
 		0x42CC60	public: virtual dgPhysEntity::~dgPhysEntity(void)
 		0x42CC70	public: virtual void * dgPhysEntity::`scalar deleting destructor'(unsigned int)
 		0x42CCA0	public: static class lvlMaterialMgr & lvlMaterialMgr::GetInstance(void)
 		0x42CD50	public: mmHUD::mmHUD(void)
 		0x42D280	public: void mmHUD::PostChatMessage(char *)
 		0x42D2E0	public: virtual void mmHUD::ResChange(int,int)
 		0x42D3C0	public: virtual mmHUD::~mmHUD(void)
 		0x42D560	public: void mmHUD::StartTimers(void)
 		0x42D580	public: void mmHUD::StopTimers(void)
 		0x42D5A0	public: void mmHUD::ResetTimers(void)
 		0x42D5E0	public: void mmHUD::Init(char *,class mmPlayer *,int)
 		0x42D910	public: void mmHUD::Enable(void)
 		0x42D970	public: void mmHUD::Disable(int)
 		0x42D9D0	public: void mmHUD::Toggle(void)
 		0x42D9F0	public: void mmHUD::ToggleExternalView(void)
 		0x42DA90	public: void mmHUD::SetDash(int)
 		0x42DAB0	public: void mmHUD::ActivateDash(void)
 		0x42DAE0	public: void mmHUD::DeactivateDash(void)
 		0x42DB10	public: int mmHUD::IsDashActive(void)
 		0x42DB20	public: virtual void mmHUD::Reset(void)
 		0x42DB60	public: void mmHUD::SetTransparency(bool)
 		0x42DB70	public: void mmHUD::PostUpdate(void)
 		0x42DBC0	public: virtual void mmHUD::Update(void)
 		0x42DF10	public: virtual void mmHUD::UpdatePaused(void)
 		0x42DF40	public: virtual void mmHUD::Cull(void)
 		0x42E040	public: void mmHUD::ShowSplitTime(void)
 		0x42E0A0	public: void mmHUD::SetStandings(int,int)
 		0x42E0E0	public: void mmHUD::PostLapTime(bool)
 		0x42E140	public: void mmHUD::SetLapTime(int,int,bool)
 		0x42E1D0	public: void mmHUD::SetWPCleared(int,int)
 		0x42E1F0	public: void mmHUD::SetMessage(struct LocString *,float,int)
 		0x42E240	public: void mmHUD::SetMessage2(struct LocString *)
 		0x42E270	public: void mmHUD::SetScore(char *)
 		0x42E290	public: void mmHUD::AddPlayer(char const *,unsigned long,int,int)
 		0x42E2C0	public: void mmHUD::SetScore(unsigned long,int)
 		0x42E2E0	public: void mmHUD::RemovePlayer(unsigned long)
 		0x42E300	public: void mmHUD::ActivateGold(void)
 		0x42E310	public: void mmHUD::DeactivateGold(void)
 		0x42E320	public: void mmHUD::GetTime(char *,float)
 		0x42E340	public: void mmHUD::PlayNetAlert(void)
 		0x42E360	public: void mmHUD::TogglePositionDisplay(int)
 		0x42E3C0	public: void mmHUD::GetPosHdg(class Vector4 &)
 		0x42E420	public: mmTimer::mmTimer(void)
 		0x42E480	public: virtual mmTimer::~mmTimer(void)
 		0x42E490	public: void mmTimer::Init(int,float,int)
 		0x42E4C0	public: float mmTimer::GetTime(void)
 		0x42E4D0	public: virtual void mmTimer::Update(void)
 		0x42E5F0	public: virtual void mmTimer::Reset(void)
 		0x42E610	public: void mmTimer::Start(void)
 		0x42E630	public: void mmTimer::Stop(void)
 		0x42E640	public: void mmTimer::StartStop(void)
 		0x42E650	public: mmArrow::mmArrow(void)
 		0x42E710	public: virtual mmArrow::~mmArrow(void)
 		0x42E770	public: void mmArrow::Init(class Matrix34 *)
 		0x42E780	public: virtual void mmArrow::Reset(void)
 		0x42E790	public: void mmArrow::SetInterest(class Vector3 *)
 		0x42E7A0	private: void mmArrow::ReColorArrow(int)
 		0x42E7F0	public: virtual void mmArrow::Update(void)
 		0x42EA50	public: virtual void * mmHUD::`scalar deleting destructor'(unsigned int)
 		0x42EA80	public: virtual mmExternalView::~mmExternalView(void)
 		0x42EAE0	public: virtual void * mmTimer::`scalar deleting destructor'(unsigned int)
 		0x42EB10	public: virtual void * mmArrow::`scalar deleting destructor'(unsigned int)
 		0x42EB40	public: void Vector3::Scale(float)
 		0x42EB60	public: mmHudMap::mmHudMap(void)
 		0x42EC70	public: virtual mmHudMap::~mmHudMap(void)
 		0x42EC80	public: void mmHudMap::Init(class Matrix34 *,class mmGame *,char *)
 		0x42EE90	public: virtual void mmHudMap::Reset(void)
 		0x42EEA0	public: void mmHudMap::RegisterOpponents(struct OppIconInfo *,int)
 		0x42EEC0	public: void mmHudMap::RegisterCopsnRobbers(class Vector3 * *)
 		0x42EEE0	public: void mmHudMap::Activate(void)
 		0x42EEF0	public: void mmHudMap::Deactivate(void)
 		0x42EF00	protected: int mmHudMap::GetNextMapMode(void)
 		0x42EF20	protected: int mmHudMap::GetCurrentMapMode(void)
 		0x42EF30	protected: void mmHudMap::SetMapMode(int)
 		0x42F1A0	public: virtual void mmHudMap::Update(void)
 		0x42F1B0	public: virtual void mmHudMap::Cull(void)
 		0x42F580	private: void mmHudMap::DrawIcon(enum mmHudMap::IconType,class Matrix34 const &)
 		0x42F600	void DrawColoredTri(unsigned int,class Matrix34 const &)
 		0x42F690	private: void mmHudMap::DrawPlayer(void)
 		0x42F6F0	private: void mmHudMap::DrawIndicator(enum mmHudMap::IndicatorType,class Vector3 const &)
 		0x42F7D0	private: void mmHudMap::DrawOpponents(void)
 		0x42F830	private: void mmHudMap::DrawCops(void)
 		0x42F890	private: void mmHudMap::DrawWaypoints(void)
 		0x42F9A0	private: void mmHudMap::DrawCopsnRobbers(void)
 		0x42FA00	public: void mmHudMap::ToggleMapRes(void)
 		0x42FA10	public: void mmHudMap::ToggleMapOrient(void)
 		0x42FA20	public: void mmHudMap::SetZoomIn(bool)
 		0x42FA30	public: bool mmHudMap::GetZoomIn(void)
 		0x42FA40	public: void mmHudMap::SetOrient(bool)
 		0x42FA50	public: bool mmHudMap::GetOrient(void)
 		0x42FA60	public: virtual void mmHudMap::FileIO(class datParser &)
 		0x42FCC0	public: virtual void * mmHudMap::`scalar deleting destructor'(unsigned int)
 		0x42FCF0	class Matrix44 & Convert(class Matrix44 &,class Matrix34 const &)
 		0x42FD60	public: virtual char * mmHudMap::GetClassName(void)
 		0x42FD70	public: mmCarRoadFF::mmCarRoadFF(void)
 		0x42FDB0	public: virtual mmCarRoadFF::~mmCarRoadFF(void)
 		0x42FE10	public: void mmCarRoadFF::AssignProperties(float,int)
 		0x42FE20	public: void mmCarRoadFF::SetFGVals(float,float,float)
 		0x42FF10	public: void mmCarRoadFF::Start(void)
 		0x42FF30	public: void mmCarRoadFF::Stop(void)
 		0x42FF40	public: virtual void mmCarRoadFF::Reset(void)
 		0x42FF70	public: int mmCarRoadFF::IsPlaying(void)
 		0x42FF80	public: virtual void mmCarRoadFF::Update(void)
 		0x42FFD0	public: void mmCarRoadFF::UpdateVals(void)
 		0x430020	public: virtual void * mmCarRoadFF::`scalar deleting destructor'(unsigned int)
 		0x430050	public: mmRainAudio::mmRainAudio(void)
 		0x430220	public: mmRainAudio::~mmRainAudio(void)
 		0x430260	public: void mmRainAudio::SetInterior(unsigned char)
 		0x4302F0	public: void mmRainAudio::ShelterOn(void)
 		0x430350	public: void mmRainAudio::ShelterOff(void)
 		0x4303C0	public: void mmRainAudio::Update(void)
 		0x430610	public: mmDashView::mmDashView(void)
 		0x4307B0	public: virtual mmDashView::~mmDashView(void)
 		0x430890	public: void mmDashView::Init(char *,class mmPlayer *)
 		0x430A90	private: void mmDashView::LoadPkg(char *)
 		0x430C30	private: void mmDashView::LoadPivotInfo(char *)
 		0x430D90	public: virtual void mmDashView::Reset(void)
 		0x430DA0	public: virtual void mmDashView::BeforeSave(void)
 		0x430E00	public: virtual void mmDashView::AfterLoad(void)
 		0x430E60	public: void mmDashView::ActivateUntilTransitionIsOver(void)
 		0x430E80	public: void mmDashView::Activate(void)
 		0x430EA0	public: void mmDashView::Deactivate(void)
 		0x430EC0	public: void mmDashView::TempDeactivate(void)
 		0x430ED0	public: virtual void mmDashView::Update(void)
 		0x430FB0	public: virtual void mmDashView::Cull(void)
 		0x4315D0	private: virtual void mmDashView::FileIO(class datParser &)
 		0x4317B0	public: mmExternalView::mmExternalView(void)
 		0x431840	public: void mmExternalView::Init(class mmPlayer *)
 		0x431880	public: virtual void mmExternalView::ResChange(int,int)
 		0x4319D0	public: virtual void mmExternalView::Reset(void)
 		0x4319E0	public: virtual void mmExternalView::Update(void)
 		0x4319F0	public: virtual void mmExternalView::Cull(void)
 		0x431B50	public: virtual void * mmDashView::`scalar deleting destructor'(unsigned int)
 		0x431B80	public: virtual asLinearCS::~asLinearCS(void)
 		0x431B90	public: virtual RadialGauge::~RadialGauge(void)
 		0x431BE0	public: virtual void * mmExternalView::`scalar deleting destructor'(unsigned int)
 		0x431C10	public: mmSlidingGauge::~mmSlidingGauge(void)
 		0x431C20	public: virtual char * mmExternalView::GetClassNameA(void)
 		0x431C30	public: virtual char * mmDashView::GetClassNameA(void)
 		0x431C40	public: mmViewMgr::mmViewMgr(void)
 		0x431C60	public: virtual mmViewMgr::~mmViewMgr(void)
 		0x431C80	public: void mmViewMgr::Init(class mmHUD *,class mmHudMap *,class mmPlayer *)
 		0x431D10	public: void mmViewMgr::SetViewSetting(int)
 		0x432100	public: virtual void mmViewMgr::Update(void)
 		0x432110	public: virtual void * mmViewMgr::`scalar deleting destructor'(unsigned int)
 		0x432140	public: mmIcons::mmIcons(void)
 		0x432210	public: virtual mmIcons::~mmIcons(void)
 		0x432290	public: void mmIcons::Init(class Matrix34 *,float,float,int)
 		0x4322F0	public: void mmIcons::RegisterOpponents(struct OppIconInfo *,int,void *)
 		0x432390	public: virtual void mmIcons::Update(void)
 		0x4323D0	public: virtual void mmIcons::Cull(void)
 		0x432C10	public: virtual void * mmIcons::`scalar deleting destructor'(unsigned int)
 		0x432C40	public: mmAmbientAudio::mmAmbientAudio(class mmPlayer *)
 		0x432D00	public: mmAmbientAudio::~mmAmbientAudio(void)
 		0x432D10	public: void mmAmbientAudio::Update(void)
 		0x432F70	public: mmCDPlayer::mmCDPlayer(void)
 		0x433000	public: void mmCDPlayer::Init(class mmHUD *)
 		0x4330F0	public: virtual void mmCDPlayer::Reset(void)
 		0x433100	public: virtual void mmCDPlayer::Update(void)
 		0x433170	public: virtual void mmCDPlayer::Cull(void)
 		0x433370	public: void mmCDPlayer::PlayStop(void)
 		0x4333F0	public: void mmCDPlayer::NextTrack(void)
 		0x433460	public: void mmCDPlayer::PrevTrack(void)
 		0x4334D0	public: void mmCDPlayer::Toggle(void)
 		0x433640	public: virtual void * mmCDPlayer::`scalar deleting destructor'(unsigned int)
 		0x433670	public: virtual mmCDPlayer::~mmCDPlayer(void)
 		0x4336D0	public: virtual bool mmSingleRaceMusicData::LoadMusic(char *)
 		0x433890	private: bool mmSingleRaceMusicData::LoadMusicSegments(class Stream *,short)
 		0x433A60	public: mmGameSingle::mmGameSingle(void)
 		0x433A90	public: virtual mmGameSingle::~mmGameSingle(void)
 		0x433AA0	public: virtual int mmGameSingle::Init(void)
 		0x433AB0	public: virtual void mmGameSingle::InitOtherPlayers(void)
 		0x433AC0	public: virtual void mmGameSingle::Reset(void)
 		0x433B50	protected: void mmGameSingle::EnableRacers(void)
 		0x433C00	protected: void mmGameSingle::DisableRacers(void)
 		0x433C70	public: virtual void mmGameSingle::HitWaterHandler(void)
 		0x433C80	public: virtual void mmGameSingle::Update(void)
 		0x433C90	public: virtual void mmGameSingle::UpdateGameInput(int)
 		0x433CA0	public: virtual void mmGameSingle::UpdateGame(void)
 		0x433CB0	protected: bool mmGameSingle::UpdateRewards(void)
 		0x433EF0	public: virtual void * mmGameSingle::`scalar deleting destructor'(unsigned int)
 		0x433F20	public: virtual void mmGameSingle::UpdateDebugKeyInput(int)
 		0x433F30	public: mmRewardRecord::~mmRewardRecord(void)
 		0x433F40	public: bool mmGameMusicData::Load(char *,char *)
 		0x433FB0	public: short mmGameMusicData::GetNumDMusicChoiceGroups(class Stream *)
 		0x434000	public: short mmGameMusicData::RandomizeNumber(short)
 		0x434060	private: bool mmGameMusicData::LoadAmbientSFX(char *)
 		0x434190	private: bool mmGameMusicData::LoadAmbientSFXSegments(class Stream *,short)
 		0x434250	public: virtual bool mmGameMusicData::LoadMusic(char *)
 		0x434260	public: mmWaypoints::mmWaypoints(void)
 		0x434370	public: virtual mmWaypoints::~mmWaypoints(void)
 		0x434430	public: int mmWaypoints::Init(class mmPlayer *,char *,int,int,int,int,unsigned int)
 		0x434540	public: void mmWaypoints::InitStatic(class mmPlayer *,int,unsigned int)
 		0x434700	public: void mmWaypoints::ReInit(int,char *,unsigned int)
 		0x434960	public: float mmWaypoints::GetStartAngle(void)
 		0x434980	public: int mmWaypoints::SaveCSV(char *)
 		0x434A70	public: int mmWaypoints::LoadCSV(char *,int)
 		0x435240	public: virtual void mmWaypoints::Cull(void)
 		0x435280	public: virtual void mmWaypoints::Update(void)
 		0x4357D0	public: void mmWaypoints::DeactivateFinish(void)
 		0x4357E0	public: virtual void mmWaypoints::Reset(void)
 		0x4358F0	public: void mmWaypoints::GetStart(class Vector3 &)
 		0x435930	public: void mmWaypoints::GetWaypoint(int,class Vector3 &)
 		0x435970	public: float mmWaypoints::GetHeading(int)
 		0x4359A0	protected: void mmWaypoints::GenerateHitRooms(void)
 		0x435A00	public: int mmWaypoints::GetHitRoom(int)
 		0x435A20	public: void mmWaypoints::SetArrow(void)
 		0x435A50	public: float mmWaypoints::GetCurrentDistance(void)
 		0x435AA0	public: void mmWaypoints::ResetAllTags(void)
 		0x435B10	public: void mmWaypoints::GetClosestWaypoint(void)
 		0x435BD0	protected: void mmWaypoints::CycleCurrentWaypoint(int)
 		0x435C40	public: void mmWaypoints::GetNextWaypoint(void)
 		0x435C50	public: void mmWaypoints::GetLastWaypoint(void)
 		0x435C60	protected: void mmWaypoints::SetCurrentGoals(int)
 		0x435CA0	public: int mmWaypoints::AnyDrawn(void)
 		0x435CE0	public: int mmWaypoints::AIWPHit(int,int,class Matrix34,class Vector3,float)
 		0x435DE0	public: int mmWaypoints::AnyWPHits(int)
 		0x435F60	protected: void mmWaypoints::ClearWaypoint(int)
 		0x4360C0	public: void mmWaypoints::DisplayHUDMessage(int)
 		0x4363A0	public: virtual void * mmWaypoints::`scalar deleting destructor'(unsigned int)
 		0x4363D0	public: mmWPHUD::mmWPHUD(void)
 		0x4364D0	public: virtual mmWPHUD::~mmWPHUD(void)
 		0x436580	public: void mmWPHUD::SetWPCleared(void)
 		0x4365C0	public: void mmWPHUD::SetStandings(int,int)
 		0x436600	public: void mmWPHUD::Init(int,int *,int *,int)
 		0x4368D0	public: virtual void mmWPHUD::Reset(void)
 		0x436920	public: virtual void mmWPHUD::Update(void)
 		0x436950	public: virtual void mmWPHUD::Cull(void)
 		0x436960	public: mmCircuitHUD::mmCircuitHUD(void)
 		0x436A60	public: virtual mmCircuitHUD::~mmCircuitHUD(void)
 		0x436B50	public: void mmCircuitHUD::Init(void)
 		0x4370D0	public: virtual void mmCircuitHUD::Update(void)
 		0x4370E0	public: void mmCircuitHUD::SetStandings(int,int)
 		0x437120	public: void mmCircuitHUD::SetLapTime(int,float,char *,int)
 		0x4371C0	public: void mmCircuitHUD::SetWPCleared(int,int)
 		0x437200	public: virtual void mmCircuitHUD::Reset(void)
 		0x4372A0	public: mmCRHUD::mmCRHUD(void)
 		0x437430	public: virtual mmCRHUD::~mmCRHUD(void)
 		0x437560	public: void mmCRHUD::Init(class Matrix34 *,char *,enum mmCRGameClass)
 		0x437D40	public: void mmCRHUD::ToggleScores(void)
 		0x437D70	public: void mmCRHUD::AddPlayer(char const *,unsigned long,int,unsigned int)
 		0x437EC0	public: void mmCRHUD::UnPackColor(unsigned int,class Vector4 &)
 		0x437F40	public: void mmCRHUD::SetScore(char *)
 		0x437F60	public: void mmCRHUD::SetName(char *,int)
 		0x437FE0	public: void mmCRHUD::SetScore(unsigned long,int)
 		0x438050	public: void mmCRHUD::RemovePlayer(unsigned long)
 		0x4381E0	public: void mmCRHUD::ActivateGold(void)
 		0x4381F0	public: void mmCRHUD::DeactivateGold(void)
 		0x438200	public: void mmCRHUD::ActivateRosterGold(unsigned long)
 		0x438240	public: void mmCRHUD::DeactivateRosterGold(void)
 		0x438270	public: void mmCRHUD::UpdateGold(void)
 		0x4382E0	public: virtual void mmCRHUD::PostUpdate(void)
 		0x438300	public: virtual void mmCRHUD::Update(void)
 		0x438310	public: virtual void mmCRHUD::Reset(void)
 		0x438320	public: void mmCRHUD::SetBlueScore(int)
 		0x438360	public: void mmCRHUD::SetRedScore(int)
 		0x4383A0	public: mmCollideHUD::mmCollideHUD(void)
 		0x4383D0	public: virtual mmCollideHUD::~mmCollideHUD(void)
 		0x438460	public: void mmCollideHUD::Init(int,int *,int *,int)
 		0x4386F0	public: virtual void mmCollideHUD::Update(void)
 		0x438700	public: virtual void mmCollideHUD::Reset(void)
 		0x438720	public: void mmCollideHUD::SetBangerCount(int)
 		0x438760	public: void mmCollideHUD::SetVehicleCount(int)
 		0x4387A0	public: virtual void * mmWPHUD::`scalar deleting destructor'(unsigned int)
 		0x4387D0	public: virtual void * mmCircuitHUD::`scalar deleting destructor'(unsigned int)
 		0x438800	public: virtual void * mmNumber::`vector deleting destructor'(unsigned int)
 		0x438860	public: virtual void * mmTextNode::`vector deleting destructor'(unsigned int)
 		0x4388C0	public: virtual void * mmCRHUD::`scalar deleting destructor'(unsigned int)
 		0x4388F0	public: virtual void * mmCollideHUD::`scalar deleting destructor'(unsigned int)
 		0x438920	public: virtual mmGameHUD::~mmGameHUD(void)
 		0x438930	public: virtual void * mmGameHUD::`scalar deleting destructor'(unsigned int)
 		0x438960	public: virtual void mmWPHUD::PostUpdate(void)
 		0x438970	public: virtual void mmCircuitHUD::PostUpdate(void)
 		0x438980	public: virtual bool mmSingleRoamMusicData::LoadMusic(char *)
 		0x438B00	private: bool mmSingleRoamMusicData::LoadMusicSegments(class Stream *,short)
 		0x438CC0	public: mmGameMulti::mmGameMulti(void)
 		0x438E60	public: virtual mmGameMulti::~mmGameMulti(void)
 		0x438F40	public: virtual int mmGameMulti::Init(void)
 		0x439130	public: virtual void mmGameMulti::HitWaterHandler(void)
 		0x439230	public: virtual void mmGameMulti::DropThruCityHandler(void)
 		0x439240	public: virtual void mmGameMulti::InitGameStrings(void)
 		0x439470	public: void mmGameMulti::SetFinishCam(void)
 		0x4394E0	protected: void mmGameMulti::StartXYZ(int,class Vector3 &,class Vector3 &,float,float)
 		0x439710	public: void mmGameMulti::SystemMessageCB(void *,void *)
 		0x439AF0	public: void mmGameMulti::GameMessageCB(void *,void *)
 		0x43A3B0	public: void mmGameMulti::BootStrapCars(void)
 		0x43A4D0	public: virtual void mmGameMulti::BeDone(int)
 		0x43A5D0	public: virtual void mmGameMulti::Reset(void)
 		0x43A6E0	public: void mmGameMulti::ClearNetObjects(void)
 		0x43A720	public: virtual void mmGameMulti::InitOtherPlayers(void)
 		0x43A750	public: virtual void mmGameMulti::InitRoster(void)
 		0x43A7F0	public: void mmGameMulti::SendPosition(void)
 		0x43A900	public: virtual void mmGameMulti::Update(void)
 		0x43A980	public: virtual void mmGameMulti::UpdateGame(void)
 		0x43A9B0	public: void mmGameMulti::UpdateScore(void)
 		0x43ADA0	public: void mmGameMulti::ClearRank(void)
 		0x43ADC0	public: virtual void mmGameMulti::UpdateDebugKeyInput(int)
 		0x43ADD0	public: void mmGameMulti::RegisterMapNetObjects(int)
 		0x43AEF0	public: void mmGameMulti::DeactivateMapNetObject(int)
 		0x43AF20	public: void mmGameMulti::ActivateMapNetObject(int)
 		0x43AF60	public: class mmNetObject * mmGameMulti::GetInactiveNetObject(void)
 		0x43AF90	public: int mmGameMulti::GetInactiveNetObjectIndex(void)
 		0x43AFB0	public: class mmNetObject * mmGameMulti::GetNetObject(unsigned long,int)
 		0x43AFF0	public: int mmGameMulti::GetNetObjectIndex(unsigned long,int)
 		0x43B040	protected: void mmGameMulti::EnableRacers(void)
 		0x43B0E0	protected: void mmGameMulti::DisableRacers(void)
 		0x43B140	public: void mmGameMulti::QuitNetwork(void)
 		0x43B170	public: void mmGameMulti::PlayerFinishedLoading(void)
 		0x43B1D0	public: void mmGameMulti::PlayerClearLoaded(void)
 		0x43B220	public: int mmGameMulti::ParseChatMessage(char *,int)
 		0x43B310	protected: bool mmGameMulti::SortResults(unsigned long,float,int)
 		0x43B390	protected: void mmGameMulti::UpdateResults(int)
 		0x43B4C0	public: void mmGameMulti::BroadCastCarTuning(int)
 		0x43B530	public: virtual void mmGameMulti::SendChatMessage(char *)
 		0x43B5A0	public: void mmGameMulti::SendToChatMessage(char *,unsigned long)
 		0x43B610	public: void mmGameMulti::SendTimeMsg(unsigned long)
 		0x43B630	public: void mmGameMulti::SendCarTuning(char const *,unsigned long)
 		0x43B640	public: void mmGameMulti::SendHostCars(unsigned long)
 		0x43B6C0	public: void mmGameMulti::FinishMessage(int)
 		0x43B780	public: void mmGameMulti::BootPlayerCB(void *,void *)
 		0x43B7C0	public: void mmGameMulti::UpdateNetWorkAudio(void)
 		0x43B7D0	public: void mmGameMulti::SendLobbyResults(int,unsigned int,float)
 		0x43B870	protected: unsigned long mmGameMulti::GetCarCRC(char *)
 		0x43B8B0	public: void mmGameMulti::SendMsg(int)
 		0x43B8D0	public: void mmGameMulti::SendBootMsg(unsigned long)
 		0x43B8F0	protected: void mmGameMulti::SendFinishAck(unsigned long,float,int)
 		0x43B930	protected: void mmGameMulti::SendFinishReq(float,int)
 		0x43B970	protected: void mmGameMulti::SendRaceReady(void)
 		0x43B9B0	protected: void mmGameMulti::SendGameSet(void)
 		0x43B9E0	protected: void mmGameMulti::SendCheater(unsigned long)
 		0x43BA20	protected: void mmGameMulti::SendHitWater(void)
 		0x43BB80	public: virtual void * mmGameMulti::`scalar deleting destructor'(unsigned int)
 		0x43BBB0	public: void Vector3::Dot(class Vector3 const &,class Matrix34 const &)
 		0x43BC10	public: int mmAccelCompute::Init(class Vector3,class Vector3)
 		0x43BC60	public: void mmAccelCompute::SetLatest(class Vector3,float)
 		0x43BD70	public: mmNetPath::mmNetPath(void)
 		0x43BDB0	public: mmNetPath::~mmNetPath(void)
 		0x43BDC0	public: void mmNetPath::Reset(void)
 		0x43BDF0	public: void mmNetPath::Compute(class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &)
 		0x43BFE0	public: void mmNetPath::Solve(class Vector3 &,class Vector3 &,float)
 		0x43C080	public: mmNetObject::mmNetObject(void)
 		0x43C240	public: virtual mmNetObject::~mmNetObject(void)
 		0x43C260	public: void mmNetObject::ResetValues(void)
 		0x43C370	public: void mmNetObject::Clear(void)
 		0x43C480	public: void mmNetObject::Activate(void)
 		0x43C4B0	public: void mmNetObject::Deactivate(void)
 		0x43C4E0	public: void mmNetObject::Init(class vehCar *,char *,float,int,unsigned long,char *,bool)
 		0x43C5D0	public: void mmNetObject::ReInit(class vehCar *,char *,float,int,unsigned long,char *,bool)
 		0x43C740	public: void mmNetObject::SetCar(class vehCar *)
 		0x43C750	public: void mmNetObject::Set(int)
 		0x43C760	public: void mmNetObject::SetActive(int)
 		0x43C780	public: void mmNetObject::SetScore(int)
 		0x43C790	public: void mmNetObject::SetInputData(void)
 		0x43C820	public: int mmNetObject::SetPositionData(unsigned long)
 		0x43CC90	public: void mmNetObject::InputUpdate(struct NET_INPUTDATA *,float)
 		0x43CD10	public: void mmNetObject::PositionUpdate(struct NET_POSDATA *,float)
 		0x43D700	public: float mmNetObject::GetPositionApproach(class Vector3 const &,class Vector3 const &)
 		0x43D750	public: float mmNetObject::GetAngleApproach(float,float)
 		0x43D760	public: void mmNetObject::Predict(void)
 		0x43D850	public: virtual void mmNetObject::Update(void)
 		0x43D980	public: virtual void mmNetObject::Cull(void)
 		0x43DD00	public: virtual void * mmNetObject::`scalar deleting destructor'(unsigned int)
 		0x43DD50	public: void Vector3::operator*=(class Vector3 const &)
 		0x43DD80	public: void Vector4::Set(float,float,float,float)
 		0x43DDA0	public: float Vector4::Dot(class Vector4 const &)const 
 		0x43DDE0	nullsub_224
 		0x43DDF0	float wpmin(float,float)
 		0x43DE10	float wpmax(float,float)
 		0x43DE30	public: mmWaypointObject::mmWaypointObject(class Vector4 &,char *,int,float,int,float)
 		0x43E010	public: virtual mmWaypointObject::~mmWaypointObject(void)
 		0x43E020	public: virtual void mmWaypointObject::Reset(void)
 		0x43E060	public: virtual void mmWaypointObject::Update(void)
 		0x43E0C0	public: void mmWaypointObject::Activate(void)
 		0x43E0D0	public: void mmWaypointObject::Deactivate(void)
 		0x43E0E0	public: void mmWaypointObject::SetHeading(float)
 		0x43E140	public: void mmWaypointObject::SetPos(class Vector3)
 		0x43E160	public: void mmWaypointObject::SetHeadingType(int)
 		0x43E170	public: void mmWaypointObject::SetRadius(float)
 		0x43E190	public: void mmWaypointObject::CalculateGatePoints(void)
 		0x43E210	public: int mmWaypointObject::PlaneHit(class Matrix34,class Vector2,class Vector2,class Vector3)
 		0x43E3B0	public: int mmWaypointObject::RadiusHit(class Vector3)
 		0x43E400	public: int mmWaypointObject::LineIntersect(class Vector2,class Vector2,class Vector2,class Vector2,float)
 		0x43E5E0	public: int mmWaypointObject::GetDrawFlag(void)
 		0x43E5F0	public: void mmWaypointObject::Move(void)
 		0x43E6C0	public: int mmWaypointObject::GetHitFlag(void)
 		0x43E6D0	public: void mmWaypointObject::SetHitFlag(int)
 		0x43E6E0	public: virtual void * mmWaypointObject::`scalar deleting destructor'(unsigned int)
 		0x43E710	public: RadialGauge::RadialGauge(void)
 		0x43E7A0	public: void RadialGauge::Init(class modStatic *,class modShader * *,class Vector3,float const *,float const *,float)
 		0x43E820	public: virtual void RadialGauge::Update(void)
 		0x43E940	public: virtual void RadialGauge::Cull(void)
 		0x43E9F0	public: void RadialGauge::Cull(class Matrix34 const *)
 		0x43ED50	private: float RadialGauge::GetArrowAngle(void)
 		0x43EE40	public: mmLinearGauge::mmLinearGauge(void)
 		0x43EE60	public: mmLinearGauge::~mmLinearGauge(void)
 		0x43EE70	public: void mmLinearGauge::Init(char *,float *,float *,int,class mmExternalView *)
 		0x43EED0	public: void mmLinearGauge::InitOverlay(char *)
 		0x43EEF0	public: void mmLinearGauge::Draw(void)
 		0x43EFB0	public: void mmSlidingGauge::Init(char *,float *,float *,int,class mmExternalView *,int)
 		0x43EFE0	public: void mmSlidingGauge::Draw(void)
 		0x43F0A0	public: mmGearIndicator::mmGearIndicator(void)
 		0x43F0C0	public: void mmGearIndicator::Init(class mmExternalView *,class mmPlayer *)
 		0x43F1F0	public: void mmGearIndicator::Draw(void)
 		0x43F260	public: mmSpeedIndicator::mmSpeedIndicator(void)
 		0x43F280	public: void mmSpeedIndicator::Init(class mmExternalView *,class vehCarSim *)
 		0x43F330	public: void mmSpeedIndicator::Draw(void)
 		0x43F450	public: virtual void * RadialGauge::`scalar deleting destructor'(unsigned int)
 		0x43F480	private: void gfxRenderState::CheckSet(unsigned char &,unsigned char)
 		0x43F4A0	public: mmWaypointInstance::mmWaypointInstance(void)
 		0x43F510	public: mmWaypointInstance::~mmWaypointInstance(void)
 		0x43F520	public: virtual class Vector3 const & mmWaypointInstance::GetPosition(void)
 		0x43F530	public: virtual class Matrix34 const & mmWaypointInstance::GetMatrix(class Matrix34 &)
 		0x43F550	public: virtual void mmWaypointInstance::SetMatrix(class Matrix34 const &)
 		0x43F570	public: void mmWaypointInstance::MakeVisible(void)
 		0x43F580	public: void mmWaypointInstance::MakeInvisible(void)
 		0x43F590	public: mmCheckpointInstance::mmCheckpointInstance(void)
 		0x43F5F0	public: mmCheckpointInstance::~mmCheckpointInstance(void)
 		0x43F600	public: virtual void mmCheckpointInstance::Init(char *,class Vector3)
 		0x43F650	public: virtual void mmCheckpointInstance::Draw(int)
 		0x43F7A0	public: virtual unsigned int mmCheckpointInstance::SizeOf(void)
 		0x43F7B0	public: mmBillInstance::mmBillInstance(void)
 		0x43F810	public: mmBillInstance::~mmBillInstance(void)
 		0x43F820	public: virtual void mmBillInstance::Init(char *,class Vector3)
 		0x43F860	public: virtual void mmBillInstance::Draw(int)
 		0x43FA10	public: virtual unsigned int mmBillInstance::SizeOf(void)
 		0x43FA20	public: mmPowerupInstance::mmPowerupInstance(void)
 		0x43FA80	public: mmPowerupInstance::~mmPowerupInstance(void)
 		0x43FA90	public: virtual void mmPowerupInstance::Init(char *,class Vector3)
 		0x43FAD0	public: virtual void mmPowerupInstance::Draw(int)
 		0x43FC20	public: virtual unsigned int mmPowerupInstance::SizeOf(void)
 		0x43FC30	public: virtual void lvlInstance::Detach(void)
 		0x43FC40	public: virtual bool lvlInstance::IsCollidable(void)
 		0x43FC50	public: virtual bool lvlInstance::IsTerrainCollidable(void)
 		0x43FC60	public: virtual void mmWaypointInstance::SetVariant(int)
 		0x43FC70	public: dgBangerActive::dgBangerActive(void)
 		0x43FD40	public: virtual dgBangerActive::~dgBangerActive(void)
 		0x43FDB0	public: virtual class lvlInstance * dgBangerActive::GetInst(void)
 		0x43FDC0	public: void dgBangerActive::Attach(class dgBangerInstance *)
 		0x43FFF0	public: void dgBangerActive::Detach(void)
 		0x440030	public: virtual void dgBangerActive::DetachMe(void)
 		0x440050	public: virtual void dgBangerActive::Update(void)
 		0x4400E0	public: virtual void dgBangerActive::PostUpdate(void)
 		0x440170	public: dgBangerActiveManager::dgBangerActiveManager(void)
 		0x440220	public: virtual dgBangerActiveManager::~dgBangerActiveManager(void)
 		0x440290	public: class dgBangerActive * dgBangerActiveManager::GetActive(class dgBangerInstance *)
 		0x4402C0	public: class dgBangerActive * dgBangerActiveManager::Attach(class dgBangerInstance *)
 		0x440350	public: void dgBangerActiveManager::Detach(class dgBangerActive *)
 		0x4403A0	public: virtual void dgBangerActiveManager::Update(void)
 		0x440500	public: virtual void dgBangerActiveManager::Reset(void)
 		0x440560	public: virtual void * dgBangerActive::`scalar deleting destructor'(unsigned int)
 		0x440590	public: virtual void * dgBangerActiveManager::`scalar deleting destructor'(unsigned int)
 		0x4405C0	public: virtual class phInertialCS * dgBangerActive::GetICS(void)
 		0x4405D0	public: int dgBangerData::LoadEntry(char *)
 		0x440600	public: virtual char const * dgBangerData::GetDirName(void)
 		0x440610	public: void dgBangerData::AdjustPrim(void)
 		0x4406E0	public: dgBangerDataManager::dgBangerDataManager(void)
 		0x440860	public: virtual dgBangerDataManager::~dgBangerDataManager(void)
 		0x440940	public: int dgBangerDataManager::AddBangerDataEntry(char const *,char const *)
 		0x440A60	public: void dgBangerDataManager::ChangeData(void)
 		0x440A90	public: virtual bool dgBangerData::Load(void)
 		0x440DB0	public: virtual bool dgBangerData::Save(void)
 		0x441170	public: void dgBangerData::AdjustBound(void)
 		0x4411C0	public: void dgBangerData::InitBound(void)
 		0x4413D0	public: virtual void * dgBangerDataManager::`scalar deleting destructor'(unsigned int)
 		0x441400	public: virtual ptxGlassBirthRules::~ptxGlassBirthRules(void)
 		0x441410	public: virtual void * ptxGlassBirthRules::`scalar deleting destructor'(unsigned int)
 		0x441440	public: virtual char * ptxGlassBirthRules::GetClassName(void)
 		0x441450	public: dgBangerData::dgBangerData(void)
 		0x441520	public: virtual char * dgBangerData::GetClassName(void)
 		0x441530	public: virtual void * dgBangerData::`scalar deleting destructor'(unsigned int)
 		0x441560	public: virtual dgBangerData::~dgBangerData(void)
 		0x4415B0	public: virtual char * dgBangerDataManager::GetClassName(void)
 		0x4415C0	public: virtual int dgBangerInstance::ComputeLod(float,float)
 		0x4415E0	public: virtual void dgBangerInstance::Draw(int)
 		0x4417B0	public: virtual void dgBangerInstance::DrawReflected(float)
 		0x4417C0	public: void dgBangerInstance::DrawTree(int)
 		0x441840	public: virtual void dgBangerInstance::DrawGlow(void)
 		0x441990	public: virtual void dgBangerInstance::DrawShadow(void)
 		0x4419A0	public: virtual void dgBangerInstance::DrawShadowMap(void)
 		0x441AB0	public: class dgBangerData * dgBangerInstance::GetData(void)
 		0x441AD0	public: virtual class dgPhysEntity * dgBangerInstance::GetEntity(void)
 		0x441AE0	public: virtual class dgPhysEntity * dgBangerInstance::AttachEntity(void)
 		0x441B20	public: virtual class Vector3 const & dgBangerInstance::GetVelocity(void)
 		0x441B40	public: virtual void dgHitBangerInstance::SetMatrix(class Matrix34 const &)
 		0x441B60	public: virtual class Matrix34 const & dgHitBangerInstance::GetMatrix(class Matrix34 &)
 		0x441B70	public: virtual class Vector3 const & dgHitBangerInstance::GetPosition(void)
 		0x441B80	public: void dgUnhitBangerInstance::InitBreakables(char const *,class dgBangerData *)
 		0x441C30	public: virtual int dgUnhitBangerInstance::Init(char const *,class Matrix34 const &,int)
 		0x441D80	public: static class dgUnhitBangerInstance * dgUnhitBangerInstance::RequestBanger(char const *,int)
 		0x441EE0	public: virtual void dgUnhitBangerInstance::Reset(void)
 		0x441F40	public: virtual void dgUnhitYBangerInstance::SetMatrix(class Matrix34 const &)
 		0x441F70	public: virtual class Matrix34 const & dgUnhitYBangerInstance::GetMatrix(class Matrix34 &)
 		0x441FC0	public: virtual class Vector3 const & dgUnhitYBangerInstance::GetPosition(void)
 		0x441FD0	public: virtual void dgUnhitMtxBangerInstance::SetMatrix(class Matrix34 const &)
 		0x441FF0	public: virtual class Matrix34 const & dgUnhitMtxBangerInstance::GetMatrix(class Matrix34 &)
 		0x442000	public: virtual class Vector3 const & dgUnhitMtxBangerInstance::GetPosition(void)
 		0x442010	public: virtual void dgUnhitBangerInstance::Impact(class lvlInstance *,class Vector3 *)
 		0x442570	public: bool dgUnhitBangerInstance::InitBound(char const *,char const *,class dgBangerData *,int)
 		0x442580	public: virtual class phBound const * dgBangerInstance::GetBound(int)
 		0x442680	public: virtual void dgHitBangerInstance::Detach(void)
 		0x4426B0	public: dgBangerManager::dgBangerManager(void)
 		0x4426E0	public: virtual dgBangerManager::~dgBangerManager(void)
 		0x442780	public: class dgHitBangerInstance * dgBangerManager::GetBanger(void)
 		0x4427E0	public: void dgBangerManager::Init(int)
 		0x442870	public: void dgBangerManager::InitGlow(char const *)
 		0x4428A0	public: virtual void dgBangerManager::Reset(void)
 		0x442910	public: virtual int dgBangerInstance::SetupGfxLights(class Matrix34 const &)const 
 		0x442920	public: virtual void * dgBangerManager::`scalar deleting destructor'(unsigned int)
 		0x442950	public: void * dgHitBangerInstance::`vector deleting destructor'(unsigned int)
 		0x4429B0	public: dgHitBangerInstance::~dgHitBangerInstance(void)
 		0x4429C0	public: void Vector3::Cross(class Vector3 const &,class Vector3 const &)
 		0x442A10	public: virtual void dgBangerInstance::SetVariant(int)
 		0x442A60	public: dgHitBangerInstance::dgHitBangerInstance(void)
 		0x442AB0	public: virtual unsigned int dgHitBangerInstance::SizeOf(void)
 		0x442AC0	j_??1lvlInstance@@QAE@XZ
 		0x442AD0	public: virtual void dgUnhitBangerInstance::ImpactCB(class dgHitBangerInstance *)
 		0x442AE0	public: virtual unsigned int dgUnhitYBangerInstance::SizeOf(void)
 		0x442AF0	public: virtual unsigned int dgUnhitMtxBangerInstance::SizeOf(void)
 		0x442B00	public: dgTreeRenderer::dgTreeRenderer(void)
 		0x442B20	public: void dgTreeRenderer::AddTree(class dgBangerInstance *,int)
 		0x442B50	public: void dgTreeRenderer::RenderTrees(void)
 		0x442C10	public: dgGlassInstance::dgGlassInstance(void)
 		0x442C30	public: static void dgGlassInstance::InitStaticSystems(void)
 		0x442C90	public: virtual void dgGlassInstance::Reset(void)
 		0x442CD0	public: virtual void dgGlassInstance::Impact(class lvlInstance *,class Vector3 *)
 		0x442E90	public: virtual void dgGlassInstance::Draw(int)
 		0x442EF0	public: virtual void dgGlassInstance::DrawGlow(void)
 		0x442F00	public: virtual unsigned int dgGlassInstance::SizeOf(void)
 		0x442F10	void InstallTextureVariantHandler(void)
 		0x442F50	class gfxImage * gfxPrepareImage(char const *,bool)
 		0x443110	public: dgStatePack::dgStatePack(void)
 		0x443180	public: dgStatePack::~dgStatePack(void)
 		0x443190	public: void dgStatePack::InitFromArgs(void)
 		0x443290	public: cityTimeWeatherLighting::cityTimeWeatherLighting(void)
 		0x443300	public: void cityTimeWeatherLighting::ComputeAmbientLightLevels(void)
 		0x443440	public: void cityTimeWeatherLighting::FileIO(class datParser &)
 		0x443530	void LoadCityTimeWeatherLighting(void)
 		0x443610	protected: bool cityLevel::IsInRoomCheckWarps(class Vector3 const &,int)
 		0x4436A0	public: static void cityLevel::SetupLighting(class Vector3 const &)
 		0x443830	void SetLightDirection(class Vector3 const *,float,float)
 		0x443860	public: cityLevel::cityLevel(void)
 		0x443910	public: virtual cityLevel::~cityLevel(void)
 		0x443930	public: virtual class lvlLevelBound const * cityLevel::GetBound(void)
 		0x443940	public: virtual class gfxTexture * cityLevel::GetEnvMap(int,class Vector3 const &,float &)
 		0x443970	public: dgRoadDecalInstance::dgRoadDecalInstance(char const *,class dgPath const &)
 		0x443B00	public: dgRoadDecalInstance::~dgRoadDecalInstance(void)
 		0x443B60	public: virtual void dgRoadDecalInstance::DrawShadow(void)
 		0x443E00	public: virtual void dgRoadDecalInstance::Draw(int)
 		0x443E10	public: virtual class Vector3 const & dgRoadDecalInstance::GetPosition(void)
 		0x443E20	public: virtual unsigned int dgRoadDecalInstance::SizeOf(void)
 		0x443E30	public: virtual class Matrix34 const & dgRoadDecalInstance::GetMatrix(class Matrix34 &)
 		0x443E40	public: virtual void dgRoadDecalInstance::SetMatrix(class Matrix34 const &)
 		0x443E50	public: virtual void cityLevel::SetObjectDetail(int)
 		0x443F30	public: virtual void cityLevel::Load(char const *)
 		0x4450E0	public: static void cityLevel::LoadProp(int,char const *,class Matrix34 const &)
 		0x445140	private: static void cityLevel::LoadPathSet(char const *,char const *)
 		0x4451E0	public: static void cityLevel::LoadPath(char const *,class Matrix34 const &,bool)
 		0x445210	private: static void cityLevel::AddWarp(int,int)
 		0x445280	public: virtual float cityLevel::GetWaterLevel(int)const 
 		0x445290	public: virtual float cityLevel::GetLightingIntensity(class Vector3 const &)const 
 		0x4452A0	public: virtual void cityLevel::SetPtxHeight(class asParticles &)
 		0x4452B0	public: virtual void cityLevel::Update(void)
 		0x4452E0	public: virtual void cityLevel::PreDraw(void)
 		0x445300	public: virtual void cityLevel::PostDraw(void)
 		0x445310	public: virtual bool cityLevel::GetBoundSphere(class Vector4 &,int)
 		0x445340	protected: void cityLevel::DecompressPvs(int)
 		0x4453E0	j_nullsub_226
 		0x4453F0	nullsub_226
 		0x445400	public: virtual void cityLevel::Draw(class gfxViewport const &,unsigned int)
 		0x4457B0	protected: void cityLevel::SetupPerRoomLighting(int)
 		0x445820	protected: void cityLevel::DrawRooms(class gfxViewport const &,unsigned int,struct cityRoomRec const *,int)
 		0x445949	cityLevel_drawSDL
 		0x445BD5	cityLevel_drawStatics
 		0x445CD7	cityLevel_drawShadows
 		0x445F55	cityLevel_drawObjects
 		0x44614B	cityLevel_drawLights
 		0x446370	protected: void cityLevel::InitFullProbe(int,int)
 		0x446920	protected: int cityLevel::FullProbe(class Vector3 const &)
 		0x446A60	public: virtual int cityLevel::FindRoomId(class Vector3 const &,int)
 		0x446C20	public: virtual int cityLevel::GetNeighborCount(int)
 		0x446C40	public: virtual int cityLevel::GetNeighbors(int *,int)
 		0x446CD0	public: virtual int cityLevel::GetTouchedNeighbors(int *,int,int,class Vector4 const &)
 		0x446D10	public: int cityLevel::GetTouchedNeighborsR(int *,int,int,class Vector4 const &,int)
 		0x446FA0	public: virtual int cityLevel::GetRoomPerimeter(int,class Vector3 * const,int)
 		0x447010	public: int cityLevel::GetLastStartRoom(void)
 		0x447020	public: virtual bool cityLevel::Collide(int,class lvlSegment &,class lvlIntersection *)
 		0x447030	public: virtual int cityLevel::GetVisitList(int *,int,class Vector3 const &,class Vector3 const &,int,int)
 		0x447290	public: void cityLevel::EnableSky(bool)
 		0x4472A0	public: void cityLevel::EnablePVS(bool)
 		0x4472C0	public: virtual void * cityLevel::`scalar deleting destructor'(unsigned int)
 		0x4472F0	public: virtual bool lvlLevel::ClampToWorld(class Vector3 &)
 		0x447300	protected: bool sdlPoly::InitNoArea(int,int,int,int,int)
 		0x447470	public: bool sdlPoly::SetQuad(int,int,float,int,float,int,float,int,float)
 		0x447670	public: bool sdlPoly::SetFlatQuad(int,int,int,int,int,float)
 		0x447850	public: bool sdlPoly::SetQuad(int,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &)
 		0x4479D0	public: bool sdlPoly::SetTri(int,class Vector3 const &,class Vector3 const &,class Vector3 const &)
 		0x447AF0	public: bool sdlPoly::SetFlatTri(int,int,int,int,float)
 		0x447C70	public: bool sdlPoly::SetWall(int,int,int,float,float)
 		0x447D50	public: bool sdlPoly::SetWall(int,class Vector3 const &,class Vector3 const &,float,float)
 		0x447ED0	public: void sdlPolyCached::InitFromPoly(class sdlPoly const *)
 		0x448030	j_nullsub_227
 		0x448040	nullsub_227
 		0x448050	public: sdlCommon::sdlCommon(void)
 		0x448090	public: static void sdlCommon::UpdateLighting(void)
 		0x4482C0	public: sdlCommon::~sdlCommon(void)
 		0x4482E0	public: virtual int sdlCommon::CollideEdgePoint(class lvlSegment &,class lvlIntersectionPoint *,int)const 
 		0x4482F0	public: virtual bool sdlCommon::CollideProbePoint(class lvlSegment &,class lvlIntersectionPoint *,float)const 
 		0x448300	public: virtual bool sdlCommon::CollideAIPoint(class lvlSegment &,class lvlIntersectionPoint *)const 
 		0x448310	public: virtual char * sdlCommon::AllocateState(void)const 
 		0x448330	public: void sdlPage16::Draw(int,unsigned int)const 
 		0x4483BF	psdl_set_texture
 		0x4483D9	psdl_draw_alleys
 		0x4485DD	psdl_draw_intersection_sidewalks
 		0x449229	psdl_draw_road
 		0x4492C3	psdl_draw_road_verylow
 		0x4494E2	psdl_draw_road_low
 		0x4496CA	psdl_draw_sidewalk_L
 		0x449890	psdl_draw_sidewalk_L_shaded
 		0x449A38	psdl_draw_sidewalk_R
 		0x449BFE	psdl_draw_sidewalk_R_shaded
 		0x449DA4	psdl_draw_road_L
 		0x449F8B	psdl_draw_road_R
 		0x44A156	psdl_draw_median_road
 		0x44C99C	psdl_draw_tunnel_junction
 		0x44FD3A	psdl_draw_roofs
 		0x44FE58	psdl_draw_intersection_surfaces
 		0x44FE92	psdl_draw_terrain_thing
 		0x44FFC3	psdl_draw_intersection_crosswalks
 		0x45016F	psdl_set_shade_color
 		0x45017F	psdl_draw_buildings_thing
 		0x4503A6	psdl_draw_slivers_thing
 		0x45079E	psdl_invalid_cmd
 		0x450880	private: static unsigned int sdlPage16::GetShadedColor(unsigned int,unsigned int)
 		0x450910	private: static unsigned int sdlPage16::GetShadedColor(unsigned int,unsigned int,unsigned int)
 		0x450930	public: int sdlPage16::GetDrawnSDLPrims(int,int *,int)const 
 		0x455830	public: int sdlPage16::Collect(class Vector4 const *,class sdlPoly *,int,int &)const 
 		0x45A4E0	public: sdlPage16::sdlPage16(int,int)
 		0x45A530	public: lvlSDL::lvlSDL(void)
 		0x45A550	public: lvlSDL::~lvlSDL(void)
 		0x45A560	public: void sdlPage16::ArcMap(float *,unsigned short const *,int,int,int)const 
 		0x45A760	public: void sdlPage16::WallMap(float *,unsigned short const *,float,int,int)const 
 		0x45A900	public: bool sdlPage16::PointInPerimeter(float,float)const 
 		0x45A9F0	public: void sdlPage16::GetCentroid(class Vector3 &)const 
 		0x45AB40	public: static void sdlPage16::FindBoundingIsoParams(class Vector4 const *,class Vector3 const *,unsigned short const *,int,int,int &,int &)
 		0x45ADF0	public: void sdlPage16::ComputeBoundSphere(class Vector4 &)const 
 		0x45AE90	public: bool sdlPage16::CollideSegment(class Vector4 const *,class lvlSegment &,class lvlIntersection &,float,float)const 
 		0x45B060	public: virtual int lvlSDL::CollidePolyToLevel(class phBoundPolygonal const *,int *,int,class phColliderBase *,class Matrix34 const *,class Matrix34 const *,class lvlIntersection *,int,int *,bool)const 
 		0x45BB90	nullsub_10
 		0x45BBA0	public: virtual int lvlSDL::CollideEdge(class lvlSegment &,class lvlIntersection *,int,int *,int)const 
 		0x45BBB0	public: virtual bool lvlSDL::CollideProbe(class lvlSegment &,class lvlIntersection *,float)const 
 		0x45BE40	public: virtual bool lvlSDL::CollideAI(class lvlSegment &,class lvlIntersection *,int *,int)const 
 		0x45BE50	public: void lvlSDL::Enumerate(int,void (__cdecl*)(class lvlSDL const &,int,int,int,unsigned short const *,void *),void *)const 
 		0x45BF90	public: static class sdlPage16 * sdlPage16::LoadBinary(class Stream *)
 		0x45C040	public: bool lvlSDL::LoadBinary(char const *)
 		0x45C540	private: static bool lvlSDL::IsoLerp(class Vector3 &,int &,class Vector3 const *,int,unsigned short const *,int,float,bool,bool)
 		0x45C660	public: static void lvlSDL::Propulate(class lvlSDL const &,int,int,int,unsigned short const *,void *)
 		0x45CB90	public: virtual class Vector3 const & lvlSDL::GetVertex(int)const 
 		0x45CBB0	_sqrtf
 		0x45CBC0	public: static bool sdlCommon::BACKFACE(class Vector3 const &,class Vector3 const &)
 		0x45CC10	float Max(float,float)
 		0x45CC30	float Lerp(float,float,float)
 		0x45CC50	public: Vector2::Vector2(void)
 		0x45CC60	public: float Vector2::Mag(void)const 
 		0x45CC80	public: float Vector2::Mag2(void)const 
 		0x45CCA0	public: Vector3::Vector3(void)
 		0x45CCB0	public: void Vector3::Set(float,float,float)
 		0x45CCD0	public: void Vector3::operator+=(class Vector3 const &)
 		0x45CD00	public: void Vector3::operator-=(class Vector3 const &)
 		0x45CD30	public: void Vector3::Subtract(class Vector3 const &)
 		0x45CD60	public: void Vector3::Normalize(void)
 		0x45CDC0	public: float Vector3::InvMag(void)const 
 		0x45CE00	public: void Vector3::Add(class Vector3 const &)
 		0x45CE40	public: void Vector3::Scale(class Vector3 const &,float)
 		0x45CE80	public: void Vector3::Cross(class Vector3 const &)
 		0x45CEC0	public: float Vector3::Dist(class Vector3 const &)const 
 		0x45CF00	public: float Vector3::FlatDist(class Vector3 const &)const 
 		0x45CF30	public: virtual int phBound::GetNumMaterials(void)const 
 		0x45CF40	public: virtual void phBound::SetFriction(float)
 		0x45CF50	public: virtual void phBound::SetElasticity(float)
 		0x45CF60	public: virtual float phBound::SetFriction(void)
 		0x45CF70	public: virtual float phBound::SetElasticity(void)
 		0x45CF80	public: virtual void phBound::ModifyInvMassMatrix(class Matrix34 *,int,class Vector3 const &)const 
 		0x45CF90	public: virtual void phBound::ModifyInvMassMatrix(class Matrix34 *,int,class Vector3 const &,class Vector3 const &)const 
 		0x45CFA0	public: virtual float phBound::EffectiveMass(class Vector3 const &,class Vector3 const &,int,float)const 
 		0x45CFB0	private: virtual int lvlLevelBound::FindImpactsSphereOneRoom(int,class phBoundSphere const *,class Vector3 const &,class phColliderBase *,class phColliderBase *,class phImpactBase *,int)const 
 		0x45CFC0	private: virtual int lvlLevelBound::FindImpactsHotdogOneRoom(int,class Vector3 const * const,class phBoundHotdog const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,int,class Vector3 const &)const 
 		0x45CFD0	void vglTexCoord2f(float,float)
 		0x45CFF0	void vglVertex3f(float,float,float)
 		0x45D080	void vglVertex3f(class Vector3)
 		0x45D110	public: int sdlPage16::GetPerimeterCount(void)const 
 		0x45D120	public: int sdlPage16::GetPerimeterVertexIndex(int)const 
 		0x45D140	public: class Vector3 const & sdlPage16::GetCodedVertex(int)const 
 		0x45D160	public: float sdlPage16::GetFloat(int)const 
 		0x45D170	public: class gfxTexture * sdlPage16::GetTexture(int)const 
 		0x45D180	public: unsigned int gfxTexture::GetColor(void)const 
 		0x45D200	public: cityPropulator::cityPropulator(class lvlSDL const &)
 		0x45D220	public: bool cityPropulator::Load(char const *,char const *,char const *)
 		0x45D270	public: cityPropulator::~cityPropulator(void)
 		0x45D290	public: int cityPropulator::LookupRule(char const *)
 		0x45D2C0	public: void cityPropulator::Propulate(int,int,int,void (__cdecl*)(int,char const *,class Matrix34 const &))
 		0x45D520	public: static void lvlAiMap::Init(int)
 		0x45D590	public: static void lvlAiMap::LoadCurrent(class lvlSDL const &,int,int,int,unsigned short const *,void *)
 		0x45D700	public: static void lvlAiMap::SetRoad(class lvlSDL const &,int,bool)
 		0x45D720	public: static void lvlAiMap::SetRoad(class lvlSDL const *,int,bool)
 		0x45D840	public: static class lvlAiRoad * lvlAiMap::GetRoad(int)
 		0x45D860	public: static unsigned int lvlAiMap::GetNumRoads(void)
 		0x45D870	public: void lvlAiRoad::LoadBinary(class Stream *)
 		0x45D910	public: static void lvlAiMap::LoadBinary(class Stream *)
 		0x45D9C0	public: static void lvlAiMap::Delete(void)
 		0x45DA00	public: static int lvlAiMap::GetRoom(int)
 		0x45DA20	public: static bool lvlAiMap::GetRoomChop(int)
 		0x45DA50	public: static int lvlAiMap::GetNumRooms(void)
 		0x45DA60	public: static int lvlAiMap::GetNumVertexs(void)
 		0x45DA70	public: static int lvlAiMap::GetNumLanes(int)
 		0x45DAA0	public: static int lvlAiMap::GetNumCablecarLanes(int)
 		0x45DAB0	public: static int lvlAiMap::GetNumSubwayLanes(int)
 		0x45DAE0	public: static int lvlAiMap::GetNumSidewalks(int)
 		0x45DAF0	public: static class Vector3 lvlAiMap::GetNormal(int)
 		0x45DC30	public: static class Vector3 lvlAiMap::GetSidewalkVertex(int,int,int)
 		0x45DF60	public: static class Vector3 lvlAiMap::GetSidewalkVertexMulti(int,int,int)
 		0x45E130	public: static class Vector3 lvlAiMap::GetSidewalkVertexSingle(int,int,int)
 		0x45E260	public: static class Vector3 lvlAiMap::GetCablecarVertex(int,int,int)
 		0x45E2A0	public: static class Vector3 lvlAiMap::GetSubwayVertex(int,int,int)
 		0x45E2E0	public: static class Vector3 lvlAiMap::GetVertex(int,int,int)
 		0x45E5F0	public: static class Vector3 lvlAiMap::GetVertexMulti(int,int,int)
 		0x45E710	public: static class Vector3 lvlAiMap::GetVertexSingle(int,int,int)
 		0x45E7F0	public: static class Vector3 lvlAiMap::GetVertexSingleCenter(int,int,int)
 		0x45E8C0	public: static int lvlAiMap::IsBlocked(int)
 		0x45E8D0	public: static int lvlAiMap::IsPedBlocked(int)
 		0x45E8E0	public: static int lvlAiMap::IsDivided(void)
 		0x45E8F0	public: static int lvlAiMap::IsAlley(void)
 		0x45E900	public: static int lvlAiMap::IsFreeway(void)
 		0x45E910	public: static int lvlAiMap::GetRoadIntersection(int)
 		0x45E930	public: static int lvlAiMap::GetIntersectionType(int)
 		0x45E980	public: static void lvlAiMap::GetStopLightPos(int,class Vector3 &,class Vector3 &,bool)
 		0x45EC80	public: static char * lvlAiMap::GetStopLightName(int)
 		0x45ECC0	public: static int lvlAiMap::GetStopLightType(int)
 		0x45ECE0	public: asBirthRule::asBirthRule(void)
 		0x45EDB0	public: virtual char const * asBirthRule::GetDirName(void)
 		0x45EDC0	public: void asBirthRule::InitSpark(struct asSparkInfo *,class asParticles &,int)
 		0x45F0A0	public: void asBirthRule::Copy(class asBirthRule *)
 		0x45F210	public: void asBirthRule::Indent(class datBaseTokenizer *,int)
 		0x45F240	public: void asBirthRule::Save(class datBaseTokenizer *,int)
 		0x45F720	public: void asBirthRule::Load(class datBaseTokenizer *)
 		0x45F900	public: virtual void asBirthRule::FileIO(class datParser &)
 		0x45FBC0	public: virtual void * asBirthRule::`scalar deleting destructor'(unsigned int)
 		0x45FBF0	public: virtual asBirthRule::~asBirthRule(void)
 		0x45FC00	public: void datParser::AddValue(char const *,int *,class datCallback *)
 		0x45FC20	public: virtual char * asBirthRule::GetClassName(void)
 		0x45FC30	void draw_textured_tri(class gfxTexture *,class Matrix34 const &,float,float,float)
 		0x45FCE0	public: fxShard::fxShard(void)
 		0x45FD20	public: fxShard::~fxShard(void)
 		0x45FD30	public: void fxShard::AddShard(class Vector3,class Vector3,class Vector3,float)
 		0x45FDA0	public: void fxShard::Update(void)
 		0x45FE30	public: void fxShard::Draw(class modShader *)
 		0x45FE70	public: fxShardManager::fxShardManager(void)
 		0x45FEE0	public: virtual fxShardManager::~fxShardManager(void)
 		0x45FF60	public: static class fxShardManager * fxShardManager::GetInstance(int)
 		0x45FF80	public: void fxShardManager::Init(int,class modShader *,int)
 		0x460010	public: void fxShardManager::SetShader(class modShader *,int)
 		0x460030	public: void fxShardManager::EmitShards(class Vector3,float,float,class Matrix34 const &)
 		0x4600B0	public: void fxShardManager::EmitAllShards(class Vector3,float,class Matrix34 const &)
 		0x460100	public: void fxShardManager::EmitShard(class Vector3,float,class Matrix34 const &)
 		0x4602A0	public: virtual void fxShardManager::Update(void)
 		0x4602D0	public: void fxShardManager::Draw(void)
 		0x460390	public: virtual void * fxShardManager::`scalar deleting destructor'(unsigned int)
 		0x4603C0	public: void * fxShard::`vector deleting destructor'(unsigned int)
 		0x460470	public: static class asSparkLut * asSparkLut::Get(char *)
 		0x4604B0	public: void asSparkLut::Init(char *)
 		0x460690	public: asLineSparks::asLineSparks(void)
 		0x4606B0	public: virtual asLineSparks::~asLineSparks(void)
 		0x460740	public: void asLineSparks::Init(int,char *)
 		0x460830	public: void asLineSparks::RadialBlast(int,class Vector3 &,class Vector3 &)
 		0x460BE0	public: void asLineSparks::Update(void)
 		0x460C20	public: void asLineSparks::Update(float)
 		0x460DE0	public: void asLineSparks::Draw(void)
 		0x460E70	public: virtual void * asLineSparks::`scalar deleting destructor'(unsigned int)
 		0x460EA0	public: virtual asCullable::~asCullable(void)
 		0x460EB0	public: asParticles::asParticles(void)
 		0x460F20	public: virtual asParticles::~asParticles(void)
 		0x460FB0	public: void asParticles::Init(int,int,int,int,struct asMeshCardVertex *)
 		0x461040	public: void asParticles::Reset(void)
 		0x461050	public: void asParticles::SetTexture(class gfxTexture *)
 		0x461090	public: void asParticles::SetTexture(char const *)
 		0x4610F0	public: void asParticles::Update(void)
 		0x461490	public: void asParticles::Blast(int,class asBirthRule *)
 		0x461580	int cmpPtx(void const *,void const *)
 		0x4615A0	public: virtual void asParticles::Cull(void)
 		0x461600	public: void asMeshCardInfo::Init(int,struct asMeshCardVertex *,int,int,int)
 		0x461770	public: void asMeshCardInfo::Draw(struct asSparkPos const *,int)
 		0x461890	public: void asMeshCardInfo::DrawShadows(struct asSparkPos const *,int)
 		0x4619E0	public: virtual void * asParticles::`scalar deleting destructor'(unsigned int)
 		0x461A10	public: void ptxGlass::Init(int,int,class gfxTexture *)
 		0x461AC0	public: void ptxGlass::AddShards(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector2 const &,class Vector2 const &,class Vector2 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &)
 		0x461F80	public: void ptxGlass::CreateShards(float,float,class Vector2 * const,class Matrix34 &,class Vector3 const &,class Vector3 const &)
 		0x462760	public: void ptxGlass::Update(float)
 		0x462AE0	public: void ptxGlass::DrawShards(int)
 		0x462CF0	public: void ptxGlass::ptxShard::SetCentroidFromVerts(void)
 		0x462D90	public: virtual void ptxGlassBirthRules::FileIO(class datParser &)
 		0x462E30	public: static void lvlProgress::BeginTask(char const *)
 		0x462E80	public: static void lvlProgress::UpdateTask(float,bool)
 		0x462F00	public: static void lvlProgress::PushSubTask(float,char *)
 		0x462F40	public: static void lvlProgress::PushSubTask(float,float,char *)
 		0x462FB0	public: static float lvlProgress::PopSubTask(void)
 		0x462FD0	public: static float lvlProgress::GetPercent(void)
 		0x463000	public: static void lvlProgress::EndTask(void)
 		0x463020	public: static void lvlProgress::SetCallback(void (__cdecl*)(char const *,int))
 		0x463030	j_nullsub_228
 		0x463040	nullsub_228
 		0x4630B0	public: virtual void lvlInstance::GetLightInfo(int,class cltLight *)
 		0x463110	public: static void * lvlInstance::operator new(unsigned int)
 		0x463170	public: static void lvlInstance::operator delete(void *)
 		0x463180	public: virtual bool lvlInstance::IsLandmark(void)
 		0x463190	int Init(char const *,class Matrix34 const &)
 		0x4631A0	public: static void lvlInstance::ResetInstanceHeap(void)
 		0x4631E0	public: static void lvlInstance::ResetAll(void)
 		0x4631F0	public: lvlInstance::lvlInstance(void)
 		0x463220	public: lvlInstance::~lvlInstance(void)
 		0x463280	public: virtual void lvlInstance::Reset(void)
 		0x463290	public: static void lvlInstance::SetShadowBillboardMtx(class Matrix44 &)
 		0x4632B0	public: virtual int lvlInstance::GetNumLightSources(void)
 		0x4632C0	protected: static int lvlInstance::GetGeomSet(char const *,char const *,int)
 		0x463940	public: bool lvlInstance::LoadBoundOnLastEntry(char const *)
 		0x463A40	public: class Vector4 & lvlInstance::GetBoundSphere(class Vector4 &)
 		0x463A80	public: bool lvlInstance::BeginGeom(char const *,char const *,int)
 		0x463BA0	public: int lvlInstance::AddGeom(char const *,char const *,int)
 		0x463BC0	public: void lvlInstance::EndGeom(void)
 		0x463D50	public: static int lvlInstance::AddSphere(float)
 		0x463D90	public: virtual int lvlInstance::Init(char const *,class Matrix34 const &,int)
 		0x463DA0	public: bool lvlInstance::InitBoundTerrain(char const *)
 		0x463F50	public: bool lvlInstance::InitBoundTerrainLocal(char const *)
 		0x4641A0	public: bool lvlInstance::NeedGhostBound(class Vector3 const *,int)
 		0x464200	public: bool lvlInstance::InitGhostBound(class phBound *,class Vector3 const *,int)
 		0x464330	public: int lvlInstance::InitGhost(char const *,class Matrix34 const &)
 		0x4643A0	public: virtual class Vector3 const & lvlInstance::GetVelocity(void)
 		0x4643B0	public: virtual class dgPhysEntity * lvlInstance::GetEntity(void)
 		0x4643C0	public: virtual class dgPhysEntity * lvlInstance::AttachEntity(void)
 		0x4643D0	public: virtual void lvlInstance::SetVariant(int)
 		0x4643E0	public: virtual float const lvlInstance::GetRadius(void)
 		0x4643F0	public: virtual void lvlInstance::DrawShadow(void)
 		0x464400	public: virtual void lvlInstance::DrawShadowMap(void)
 		0x464410	public: virtual void lvlInstance::DrawGlow(void)
 		0x464420	public: virtual void lvlInstance::DrawReflected(float)
 		0x464430	public: virtual void lvlInstance::DrawPhysics(class Vector3 const &)
 		0x464670	public: virtual int lvlInstance::SetupGfxLights(class Matrix34 const &)
 		0x464680	protected: static void lvlInstance::CreateTempBounds(void)
 		0x4647E0	protected: static void lvlInstance::DeleteTempBounds(void)
 		0x4648B0	public: virtual void lvlInstance::DrawReflectedParts(int)
 		0x4648C0	public: virtual class phBound const * lvlInstance::GetBound(int)
 		0x4649F0	public: virtual int lvlInstance::IsVisible(class gfxViewport const &)
 		0x464B00	public: void lvlInstance::PreLoadShader(int)
 		0x464B70	public: void lvlInstance::Optimize(int)
 		0x464C00	public: lvlSky::lvlSky(void)
 		0x464C90	public: virtual void lvlSky::Reset(void)
 		0x464CA0	public: virtual lvlSky::~lvlSky(void)
 		0x464CB0	public: void lvlSky::AutoInit(char const *,char const *,int)
 		0x464E90	public: void lvlSky::Init(char const *,float,float,float,int)
 		0x464F90	public: virtual void lvlSky::Update(void)
 		0x464FB0	public: virtual void lvlSky::Draw(void)
 		0x4650B0	public: virtual void lvlSky::DrawWithNoZState(void)
 		0x465140	public: virtual void lvlSky::DrawHat(void)
 		0x465270	public: void lvlSky::SetupFog(float)
 		0x465340	public: virtual void * lvlSky::`scalar deleting destructor'(unsigned int)
 		0x4653A0	public: lvlLevel::lvlLevel(void)
 		0x465400	public: virtual lvlLevel::~lvlLevel(void)
 		0x465460	public: virtual void lvlLevel::Update(void)
 		0x465470	public: virtual void lvlLevel::SetObjectDetail(int)
 		0x465480	public: void lvlLevel::MoveToRoom(class lvlInstance *,int)
 		0x4655B0	public: virtual bool lvlLevel::Collide(int,class lvlSegment &,class lvlIntersection *)
 		0x4655C0	public: virtual bool lvlLevel::GetBoundSphere(class Vector4 &,int)
 		0x4655D0	public: virtual int lvlLevel::GetVisitList(int *,int,class Vector3 const &,class Vector3 const &,int,int)
 		0x4655E0	public: void lvlLevel::RegisterDrawable(int,class datCallback)
 		0x465630	protected: void lvlLevel::CallCallbacks(int)
 		0x465680	public: void lvlLevel::ResetCallbacks(void)
 		0x465690	public: virtual class gfxTexture * lvlLevel::GetEnvMap(int,class Vector3 const &,float &)
 		0x4656A0	public: virtual void * lvlLevel::`scalar deleting destructor'(unsigned int)
 		0x4656D0	char const * CleanName(char const *)
 		0x4656F0	public: virtual bool lvlLevel::LoadInstances(char const *,char const *)
 		0x465E50	public: void lvlLevel::ResetInstances(void)
 		0x465EB0	public: virtual bool lvlLandmark::IsCollidable(void)
 		0x465EC0	public: lvlTrackManager::lvlTrackManager(void)
 		0x465ED0	public: lvlTrackManager::~lvlTrackManager(void)
 		0x465EE0	public: void lvlTrackManager::Init(class Matrix34 const &,float,int)
 		0x465F50	public: void lvlTrackManager::Reset(void)
 		0x465F60	public: void lvlTrackManager::Update(class Vector3 const &,class Vector3 const &,class gfxTexture *)
 		0x466320	public: void lvlTrackManager::Draw(void)
 		0x4663E0	private: void lvlTrackManager::AddVertex(class gfxTexture *,float,class Vector3 const &,class Vector3 const &)
 		0x466470	public: float Vector3::Dot(class Vector3 const &)const 
 		0x466490	public: float Vector3::Mag(void)const 
 		0x4664C0	public: lvlMaterial::lvlMaterial(void)
 		0x466510	public: void lvlMaterial::Load(class datAsciiTokenizer &)
 		0x4666F0	public: virtual void lvlMaterial::Save(class datAsciiTokenizer &)
 		0x4668E0	public: void lvlMaterial::Copy(class lvlMaterial const &)
 		0x466930	public: static class lvlMaterialMgr & lvlMaterialMgr::CreateInstance(void)
 		0x466990	protected: lvlMaterialMgr::lvlMaterialMgr(void)
 		0x466A00	public: static void lvlMaterialMgr::DeleteInstance(void)
 		0x466A30	public: class lvlMaterial * lvlMaterialMgr::Find(char const *)
 		0x466A40	public: class lvlMaterial * lvlMaterialMgr::Lookup(int)
 		0x466A50	public: virtual class phMaterial * lvlMaterialMgr::Load(class datAsciiTokenizer *)
 		0x466B40	public: dgPath::dgPath(char const *)
 		0x466B80	public: void dgPath::SetName(char const *)
 		0x466BC0	public: dgPath::~dgPath(void)
 		0x466BD0	public: static class dgPath * dgPath::Load(class Stream *)
 		0x466D40	public: void dgPath::Enumerate(void (__cdecl*)(char const *,class Matrix34 const &,bool),float,float)const 
 		0x467150	public: dgPathSet::dgPathSet(void)
 		0x467170	public: virtual dgPathSet::~dgPathSet(void)
 		0x4671C0	public: void dgPathSet::Kill(void)
 		0x467210	public: bool dgPathSet::Load(char const *,char const *)
 		0x4672D0	public: virtual void * dgPathSet::`scalar deleting destructor'(unsigned int)
 		0x467300	public: lvlFixedAny::lvlFixedAny(void)
 		0x467320	public: virtual void lvlFixedAny::DrawReflectedParts(int)
 		0x467420	public: virtual void lvlFixedAny::Draw(int)
 		0x467540	public: virtual void lvlFixedAny::SetVariant(int)
 		0x467580	public: virtual int lvlFixedAny::Init(char const *,class Matrix34 const &,int)
 		0x467740	public: virtual void lvlFixedAny::DrawShadowMap(void)
 		0x4677E0	public: virtual void lvlFixedAny::DrawShadow(void)
 		0x467910	public: lvlFixedRotY::lvlFixedRotY(void)
 		0x467930	public: virtual unsigned int lvlFixedRotY::SizeOf(void)
 		0x467940	public: virtual class Vector3 const & lvlFixedRotY::GetPosition(void)
 		0x467950	public: virtual int lvlFixedRotY::IsVisible(class gfxViewport const &)
 		0x4679A0	public: virtual class Matrix34 const & lvlFixedRotY::GetMatrix(class Matrix34 &)
 		0x4679F0	public: virtual void lvlFixedRotY::SetMatrix(class Matrix34 const &)
 		0x467A20	public: lvlFixedMatrix::lvlFixedMatrix(void)
 		0x467A40	public: virtual unsigned int lvlFixedMatrix::SizeOf(void)
 		0x467A50	public: virtual class Vector3 const & lvlFixedMatrix::GetPosition(void)
 		0x467A60	public: virtual int lvlFixedMatrix::IsVisible(class gfxViewport const &)
 		0x467AB0	public: virtual class Matrix34 const & lvlFixedMatrix::GetMatrix(class Matrix34 &)
 		0x467AC0	public: virtual void lvlFixedMatrix::SetMatrix(class Matrix34 const &)
 		0x467AE0	public: virtual class Vector3 const & lvlMultiRoomInstance::GetPosition(void)
 		0x467AF0	public: virtual class Matrix34 const & lvlMultiRoomInstance::GetMatrix(class Matrix34 &)
 		0x467B10	public: virtual void lvlMultiRoomInstance::SetMatrix(class Matrix34 const &)
 		0x467B30	public: virtual class dgPhysEntity * lvlMultiRoomInstance::GetEntity(void)
 		0x467B40	public: virtual class dgPhysEntity * lvlMultiRoomInstance::AttachEntity(void)
 		0x467B50	public: virtual class Vector3 const & lvlMultiRoomInstance::GetVelocity(void)
 		0x467B60	public: virtual bool lvlMultiRoomInstance::IsLandmark(void)
 		0x467B70	public: virtual bool lvlMultiRoomInstance::IsCollidable(void)
 		0x467B80	public: virtual bool lvlMultiRoomInstance::IsTerrainCollidable(void)
 		0x467BA0	public: virtual void lvlMultiRoomInstance::Draw(int)
 		0x467C20	public: virtual class phBound const * lvlMultiRoomInstance::GetBound(int)
 		0x467C30	public: virtual unsigned int lvlMultiRoomInstance::SizeOf(void)
 		0x467C40	public: static void lvlMultiRoomInstance::Create(class lvlInstance *,int)
 		0x467F70	private: lvlMultiRoomInstance::lvlMultiRoomInstance(class lvlInstance *,struct lvlMultiRoomState *,int)
 		0x467FF0	public: virtual bool lvlLandmark::IsLandmark(void)
 		0x468000	public: virtual unsigned int lvlLandmark::SizeOf(void)
 		0x468010	public: virtual int lvlLandmark::Init(char const *,class Matrix34 const &,int)
 		0x468030	public: virtual int lvlLandmark::IsVisible(class gfxViewport const &)
 		0x468090	j_nullsub_229
 		0x4680A0	nullsub_229
 		0x468140	j_nullsub_230
 		0x468150	nullsub_230
 		0x468160	j_nullsub_231
 		0x468170	nullsub_231
 		0x468180	j_nullsub_232
 		0x468190	nullsub_232
 		0x4681A0	public: dgPhysManager::dgPhysManager(void)
 		0x468250	public: virtual dgPhysManager::~dgPhysManager(void)
 		0x4682D0	public: void dgPhysManager::Reset(void)
 		0x468370	public: void dgPhysManager::DeclareMover(class lvlInstance *,int,int)
 		0x468550	public: void dgPhysManager::NewMover(class lvlInstance *,class lvlInstance *)
 		0x468670	public: void dgPhysManager::NewMover(class lvlInstance *)
 		0x468720	public: void dgPhysManager::NewMover(class lvlInstance *,class lvlInstance *,class lvlInstance *)
 		0x468860	public: void dgPhysManager::IgnoreMover(class lvlInstance *)
 		0x4688B0	public: void dgPhysManager::Update(void)
 		0x468E10	public: void dgPhysManager::ResetTable(void)
 		0x468E40	public: bool dgPhysManager::Collide(class lvlSegment &,class lvlIntersection *,int,class lvlInstance *,int,int)
 		0x469110	public: bool dgPhysManager::CollideProbe(class lvlSegment &,class lvlIntersection *,class lvlInstance *)
 		0x4692E0	public: bool dgPhysManager::TrivialCollideInstances(class lvlInstance *,class lvlInstance *)
 		0x4694E0	public: void dgPhysManager::GatherCollidables(struct dgPhysManager::CollisionTableEntry *)
 		0x469620	public: bool dgPhysManager::CollideInstances(class lvlInstance *,class lvlInstance *)
 		0x469A60	public: bool dgPhysManager::CollideTerrain(struct dgPhysManager::CollisionTableEntry *)
 		0x469EC0	public: void dgPhysManager::Draw(void)
 		0x469ED0	public: virtual void * dgPhysManager::`scalar deleting destructor'(unsigned int)
 		0x469F00	public: virtual bool dgPhysManager::TestProbe(class phSegment const &,class phIntersection *,unsigned int,int)const 
 		0x469F10	public: virtual bool dgPhysManager::TestSphere(class Vector3 const &,float,class phImpact *,unsigned int,int)const 
 		0x469F20	public: virtual class phColliderBase * dgPhysManager::PromoteInstance(class phInstance *)
 		0x469F30	public: virtual void dgPhysManager::DemoteInstance(class phInstance *)
 		0x469F40	public: virtual void dgPhysManager::KillInstance(class phInstance *)
 		0x469F50	public: virtual void dgPhysManager::DisableInstance(class phInstance *)
 		0x469F60	public: virtual void dgPhysManager::EnableInstance(class phInstance *,int)
 		0x469F70	public: virtual class phColliderBase * dgPhysManager::GetCollider(class phInstance const *)const 
 		0x469F80	public: virtual class phInstance * dgPhysManager::CreateInstance(void)
 		0x469F90	public: void lvlSegment::Set(class Vector3 const &,class Vector3 const &,int,class lvlSegmentInfo *)
 		0x46A060	public: void lvlSegment::CalculateInfo(void)
 		0x46A0F0	public: void lvlSegmentInfo::AllocateState(void)
 		0x46A120	public: virtual void dgPhysEntity::Update(void)
 		0x46A170	public: dgBoundGeometry::dgBoundGeometry(void)
 		0x46A1F0	public: dgBoundGeometry::~dgBoundGeometry(void)
 		0x46A250	public: virtual void dgBoundGeometry::SetFriction(float)
 		0x46A260	public: virtual void dgBoundGeometry::SetElasticity(float)
 		0x46A270	public: dgBoundBox::dgBoundBox(void)
 		0x46A2E0	public: dgBoundBox::~dgBoundBox(void)
 		0x46A340	public: virtual void dgBoundBox::SetFriction(float)
 		0x46A360	public: virtual void dgBoundBox::SetElasticity(float)
 		0x46A380	public: dgBoundHotdog::dgBoundHotdog(void)
 		0x46A3F0	public: dgBoundHotdog::~dgBoundHotdog(void)
 		0x46A450	public: virtual void dgBoundHotdog::SetFriction(float)
 		0x46A470	public: virtual void dgBoundHotdog::SetElasticity(float)
 		0x46A490	public: dgBoundSphere::dgBoundSphere(void)
 		0x46A500	public: dgBoundSphere::~dgBoundSphere(void)
 		0x46A560	public: virtual void dgBoundSphere::SetFriction(float)
 		0x46A580	public: virtual void dgBoundSphere::SetElasticity(float)
 		0x46A5A0	public: virtual class Vector3 const & phBoundPolygonal::GetVertex(int)const 
 		0x46A5C0	public: virtual float phBoundGeometry::GetEdgeCosine(int)const 
 		0x46A5D0	public: virtual class Vector3 const & phBoundGeometry::GetEdgeNormal(int,class Vector3 &)const 
 		0x46A5F0	public: virtual class phMaterial const * dgBoundGeometry::GetMaterial(int)const 
 		0x46A600	public: virtual int dgBoundGeometry::GetNumMaterials(void)const 
 		0x46A610	public: virtual float phBoundBox::GetEdgeCosine(int)const 
 		0x46A620	public: virtual class phMaterial const * dgBoundBox::GetMaterial(int)const 
 		0x46A630	public: virtual int dgBoundBox::GetNumMaterials(void)const 
 		0x46A640	public: virtual class phMaterial const * dgBoundHotdog::GetMaterial(int)const 
 		0x46A650	public: virtual int dgBoundHotdog::GetNumMaterials(void)const 
 		0x46A660	public: virtual class phMaterial const * dgBoundSphere::GetMaterial(int)const 
 		0x46A670	public: virtual int dgBoundSphere::GetNumMaterials(void)const 
 		0x46A680	public: virtual char * lvlLevelBound::AllocateState(void)const 
 		0x46A690	public: virtual int lvlLevelBound::TestEdge(class phSegment &,class phIntersection *,int)const 
 		0x46A6A0	public: virtual bool lvlLevelBound::TestProbe(class phSegment &,class phIntersection *,float)const 
 		0x46A6B0	public: virtual bool lvlLevelBound::TestAI(class phSegment &,class phIntersection *)const 
 		0x46A6C0	public: virtual int lvlLevelBound::TestEdgePoint(class phSegment &,class phIntersectionPoint *,int)const 
 		0x46A6D0	public: virtual bool lvlLevelBound::TestProbePoint(class phSegment &,class phIntersectionPoint *,float)const 
 		0x46A6E0	public: virtual bool lvlLevelBound::TestAIPoint(class phSegment &,class phIntersectionPoint *)const 
 		0x46A6F0	public: virtual bool lvlLevelBound::TestSphere(class Vector3 const &,float,class Vector3 &,class Vector3 &,float &)const 
 		0x46A700	public: virtual float lvlLevelBound::GetEdgeCosine(int)const 
 		0x46A710	public: virtual class Vector3 const & lvlLevelBound::GetEdgeNormal(int,class Vector3 &)const 
 		0x46A720	public: virtual class phMaterial const * lvlLevelBound::GetMaterial(int)const 
 		0x46A750	public: virtual int lvlLevelBound::CollidePolyToLevel(class phBoundPolygonal const *,int *,int,class phColliderBase *,class Matrix34 const *,class Matrix34 const *,class lvlIntersection *,int,int *,bool)const 
 		0x46B580	public: virtual bool lvlLevelBound::TrivialCollideBoxToLevel(class phBoundBox const *,int,class phColliderBase *,class Matrix34 const *,class Matrix34 const *)const 
 		0x46B620	public: static int dgImpact::CalcImpact(class dgImpact *,float,float)
 		0x46B7D0	public: int dgImpact::CalcCollision(class Vector3 const &,float,class Vector3 *,class Vector3 *,class Vector3 *,class Vector3 *,float)
 		0x46BE80	public: int dgImpact::CalcCollision(class Vector3 const &,float,class Vector3 *,class Vector3 *,class Vector3 *,class Vector3 *,class Vector3 *,class Vector3 *,bool,bool,int,int,float)
 		0x46C490	public: phSleep::phSleep(void)
 		0x46C4B0	public: phSleep::phSleep(class phInertialCS *,class phColliderBase *)
 		0x46C4E0	public: phSleep::~phSleep(void)
 		0x46C4F0	public: void phSleep::Init(class phInertialCS *,class phColliderBase *)
 		0x46C550	public: void phSleep::WakeUp(void)
 		0x46C580	public: void phSleep::WakeUpNextTime(void)
 		0x46C590	public: void phSleep::Reset(void)
 		0x46C5A0	public: void phSleep::SendToSleep(void)
 		0x46C5E0	public: void phSleep::Update(void)
 		0x46C8D0	public: void phSleep::SetAsleepCB(class datCallback *)
 		0x46C8E0	public: static void phSleep::SmoothAngInertia(class phInertialCS &,float)
 		0x46C990	public: float Vector3::Mag2(void)const 
 		0x46C9B0	public: float phImpact::EffectiveMass(void)const 
 		0x46CB70	public: void phImpact::GetLocalVelocities(class Vector3 &,class Vector3 &)const 
 		0x46CC30	public: void phImpact::GetRelDisplacement(class Vector3 *)const 
 		0x46CCF0	public: void phImpact::CalcCollision(class Vector3 const &,float,class Vector3 *,class Vector3 *,class Vector3 *)
 		0x46D1F0	public: void phImpact::Contact(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Matrix34 const &)
 		0x46D250	public: void phImpact::Impact(class Vector3 const &,class Vector3 const &,class Vector3 const &)
 		0x46D2A0	public: static float phImpact::CalcCollisionNoFriction(class phInertialCS const &,class Vector3 const &,float,class Vector3 const &)
 		0x46D340	public: void phImpact::FindFrictionAndElasticity(void)
 		0x46D3A0	public: class phMaterial const * phImpact::GetMaterial(class phColliderBase *,int)
 		0x46D3E0	public: phColliderJointed::phColliderJointed(void)
 		0x46D410	public: static void phColliderJointed::InitArray(class phColliderJointed * const,int)
 		0x46D4D0	public: void phColliderJointed::Attach(class phJoint const *)
 		0x46D4E0	public: virtual void phColliderJointed::Impact(class phImpactBase const *,class Vector3 const &,class Vector3 const &)
 		0x46D500	public: virtual void phColliderJointed::Impact(class phImpactBase const *,class Vector3 const &)
 		0x46D520	public: virtual void phColliderJointed::Contact(class phImpactBase const *,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Matrix34 const &)
 		0x46D540	public: virtual void phColliderJointed::Contact(class Vector3 const &,class phContact const *,class Matrix34 const &)
 		0x46D560	public: virtual void phColliderJointed::Contact(class Vector3 const &,class phContact const *)
 		0x46D580	public: virtual void phColliderJointed::GetInvMassMatrix(class Vector3 const &,class Matrix34 &,int)const 
 		0x46D5F0	public: virtual void phColliderJointed::GetInvMassMatrix(class Vector3 const &,class Vector3 const &,class Matrix34 &,int)const 
 		0x46D610	public: static void phCollider::InitArray(class phCollider * const,int)
 		0x46D6E0	public: void phCollider::Init(class phBound const *,class InstanceData *,class phInertialCS *,class phSleep *)
 		0x46D740	public: void phCollider::Init(class phBound const *,class phInertialCS *,class phSleep *)
 		0x46D7A0	public: void phCollider::Init(class phBound const *,class Matrix34 *,class phInertialCS *,class phSleep *)
 		0x46D800	public: void phCollider::Init(class phBound const *,class Matrix34 *)
 		0x46D870	public: void phCollider::Init(class Matrix34 *,class phBound const *)
 		0x46D8D0	public: void phCollider::Reset(void)
 		0x46D980	public: static void phColliderBase::SetColliderPenetration(float)
 		0x46D9A0	public: void phColliderBase::Reset(void)
 		0x46D9E0	public: void phColliderBase::UpdateMtx(void)
 		0x46DA20	public: void phColliderBase::Update(void)
 		0x46DA70	public: void phColliderBase::CalcMaxMoved(void)
 		0x46DB70	public: void phColliderBase::ToWorldCoords(class phIntersection *,int)const 
 		0x46DD10	public: bool phColliderBase::ColliderIsActive(void)const 
 		0x46DD20	public: void phColliderBase::GetDisp(class Vector3 const &,class Vector3 *)const 
 		0x46DD60	public: void phColliderBase::GetDisp(class Vector3 const &,class Vector3 *,long)const 
 		0x46DDB0	public: void phColliderBase::GetDisp(class Vector3 const &,int,int,int,class Vector3 *)const 
 		0x46E040	public: void phColliderBase::GetLocalVelocity(class Vector3 const &,int,int,int,class Vector3 &)const 
 		0x46E070	public: virtual void phColliderBase::Impact(class phImpactBase const *,class Vector3 const &,class Vector3 const &)
 		0x46E1B0	public: virtual void phColliderBase::Impact(class phImpactBase const *,class Vector3 const &)
 		0x46E2B0	public: virtual void phColliderBase::Contact(class phImpactBase const *,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Matrix34 const &)
 		0x46E350	public: virtual void phColliderBase::Contact(class Vector3 const &,class phContact const *,class Matrix34 const &)
 		0x46E3C0	public: virtual void phColliderBase::Contact(class Vector3 const &,class phContact const *)
 		0x46E4B0	public: void phColliderBase::SetImpactCB(class datCallback *)
 		0x46E4C0	public: void phColliderBase::SetBoundCB(class datCallback *)
 		0x46E4D0	public: void phColliderBase::SetHitCB(class datCallback *)
 		0x46E4E0	public: void phColliderBase::CallBoundCallback(class phImpactBase const *,class phContact const *,class Vector3 const &,class Vector3 const &,bool,class Matrix34 const *)
 		0x46E6F0	public: void phColliderBase::GetBoundCBImpactInfo(class phImpactBase const *,class phContact const *,struct phImpactBase::BoundCallbackData *,class Vector3 *)const 
 		0x46E7D0	public: int phColliderBase::TestSegment(class phSegment const &,class phIntersection *,int)const 
 		0x46E920	public: int phColliderBase::TestSegmentPoint(class phSegment const &,class phIntersectionPoint *,int)const 
 		0x46EA60	public: virtual void phColliderBase::GetInvMassMatrix(class Vector3 const &,class Matrix34 &,int)const 
 		0x46EA90	public: virtual void phColliderBase::GetInvMassMatrix(class Vector3 const &,class Vector3 const &,class Matrix34 &,int)const 
 		0x46EAC0	public: void phColliderBase::ApplyGravity(void)
 		0x46EB00	public: void phColliderBase::ApplyAirResistance(float,class Vector3 const &,class phBound const *)
 		0x46EDA0	public: void Matrix34::Transform(class Vector3 const &,class Vector3 &)const 
 		0x46EEA0	public: static void phContact::DisableContacts(void)
 		0x46EEB0	public: static void phContact::SetContactPenetrationScale(float)
 		0x46EED0	public: static void phContact::SetContactPenetration(void)
 		0x46EF10	public: void phContact::Init(class phImpact const &)
 		0x46F000	public: void phContact::Set(class phContact const &)
 		0x46F110	public: bool phContact::IsEqual(class phImpact const &)
 		0x46F1D0	public: void phContact::SetContactForceLimit(class phImpact const &,class Vector3 const &)
 		0x46F3F0	j_nullsub_233
 		0x46F400	nullsub_233
 		0x46F410	public: bool phContact::CalcContactForce(class phImpact const *,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 *,class Matrix34 *,float *,float,float)
 		0x4700C0	public: void phContact::SwapAB(void)
 		0x470180	public: void Vector3::operator-=(class Vector3 &)
 		0x4701B0	public: phContactMgr::phContactMgr(void)
 		0x470220	public: phContactMgr::~phContactMgr(void)
 		0x470240	public: void phContactMgr::Reset(void)
 		0x470270	private: void phContactMgr::ClearContactList(void)
 		0x4702B0	public: void phContactMgr::Resize(void)
 		0x470460	public: long phContactMgr::AllocNewContact(long)
 		0x470500	public: void phContactMgr::RemoveContact(long)
 		0x470630	public: long phContactMgr::SeekContact(long,class phImpact const &)
 		0x4706A0	public: void phContactMgr::CalcHeldContacts(class phColliderBase *,class phColliderBase *,int)
 		0x470860	public: void phContactMgr::CalcNextOverSamples(void)
 		0x4709F0	public: void phContactMgr::Update(void)
 		0x470AE0	public: bool phContactMgr::CalcContact(class phImpact &,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 *,class Matrix34 *)
 		0x470D20	public: bool phContactMgr::TestHeldContact(class phColliderBase const *,class phColliderBase const *,int *)
 		0x470E50	private: static float phContactMgr::EstMaxMoved(class Matrix34 const &,class phColliderBase const *,class phColliderBase const *)
 		0x470F20	public: int phContactMgr::SeekHeldContact(long,long,int)
 		0x470F70	private: void phContactMgr::ClearHeldContactTable(void)
 		0x470FA0	private: void phContactMgr::RemoveHeldContact(int)
 		0x4710B0	private: int phContactMgr::AddHeldContact(class phColliderBase const *,class phColliderBase const *)
 		0x4711A0	private: bool phContactMgr::AddHCEntry(int,long)
 		0x471210	private: bool phContactMgr::HCContactGone(class phHeldContact *)
 		0x471240	public: void phContactMgr::CalcHeldContact(int,long &,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 *,class Matrix34 *)
 		0x4712D0	private: void phContactMgr::HeldContactResize(void)
 		0x4713D0	private: bool phContactMgr::GetNextHeldContact(int,int *,long *,bool *)
 		0x471420	public: bool phContactMgr::SearchContact(long,long *)
 		0x471470	public: bool phContactMgr::FindNextContact(long,long *,long *)
 		0x4714E0	public: void phContactMgr::CalcImpact(class phImpact *,float)
 		0x471620	public: void phContactMgr::CullImpactList(int *,class phImpact *)
 		0x471AB0	public: void phContactMgr::Calc2Impacts(class phImpact *)
 		0x472790	public: void phContactMgr::Calc2ImpactsFixed(class phImpact *,bool)
 		0x472E20	public: void phContactMgr::Calc3Impacts(int,class phImpact *)
 		0x473310	public: void phContactMgr::ResolveThreePlusImpacts(int,class phImpact *,class Vector3 const &,class Vector3 const &,class Vector3 const &,bool)
 		0x4737B0	public: void phContactMgr::Calc3ImpactsFixed(int,class phImpact *,bool)
 		0x4738D0	public: void phContactMgr::ApplyImpact(class phImpact *,class Vector3 const &)
 		0x473EA0	public: float phContactMgr::GetCMSeconds(void)const 
 		0x473ED0	public: float phContactMgr::GetCMInvSeconds(void)const 
 		0x473F00	public: void phContactMgr::SetCMOversampleTime(float)
 		0x473F20	public: long phContactMgr::CalcContactHash(int,int,int,long,long)
 		0x474000	public: void Vector3::SubtractScaled(class Vector3 const &,float)
 		0x474030	public: static bool phCollision::SphereApplyCenterForceToPoly(class phForceSphere const *,class phColliderBase &,class phBoundPolygonal const *,class phColliderBase &)
 		0x4746F0	public: static void phCollision::SphereApplyCenterForceToSphere(class phForceSphere const *,class phColliderBase &,class phBoundSphere const *,class phColliderBase &)
 		0x474860	public: static void phCollision::SphereApplyCenterForceToHotdog(class phForceSphere const *,class phColliderBase &,class phBoundHotdog const *,class phColliderBase &)
 		0x474A70	public: static int phCollision::TestBoundGeneric(class phBound const *,class phColliderBase &,class phBound const *,class phColliderBase &,class phIntersection *,class phIntersection *,class phImpact *,int,int,class Vector3 const &)
 		0x475380	public: static int phCollision::TestBoundGeneric(class phBound const *,class phBound const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phIntersection *,class phIntersection *,class phImpact *,int,int,class Vector3 const &,bool)
 		0x475B00	public: static void phCollision::TestBoundForce(class phBound const *,class phColliderBase &,class phBound const *,class phColliderBase &,class phImpact *,int,class Vector3 const &)
 		0x475B80	public: static void phCollision::GetRelDisp(class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Vector3 const &,class Vector3 *)
 		0x475C50	public: void phColliderBase::CopyLastMatrix(class Matrix34 *,long)const 
 		0x475CB0	public: static void phInertialCS::InitArray(class phInertialCS * const,int)
 		0x475D40	public: phInertialCS::phInertialCS(void)
 		0x475DE0	public: void phInertialCS::Zero(void)
 		0x475E10	public: void phInertialCS::Reset(void)
 		0x475E20	public: void phInertialCS::Freeze(void)
 		0x475E60	public: void phInertialCS::ZeroForces(void)
 		0x475FC0	public: void phInertialCS::Init(float,float,float,float)
 		0x476080	public: void phInertialCS::InitFromValues(float,float,class Vector3 const &,class Vector3 const &)
 		0x4760D0	public: void phInertialCS::InitBoxMass(float,float,float,float)
 		0x476140	public: void phInertialCS::InitBoxDensity(float,float,float,float)
 		0x476170	public: void phInertialCS::InitSphereMass(float,float)
 		0x4761A0	public: void phInertialCS::InitSphereDensity(float,float)
 		0x4761D0	public: void phInertialCS::InitCylinderMass(float,float,float,char)
 		0x476260	public: void phInertialCS::InitCylinderDensity(float,float,float,char)
 		0x476290	public: void phInertialCS::InitHotdogMass(float,float,float,char)
 		0x476400	public: void phInertialCS::InitHotdogDensity(float,float,float,char)
 		0x476440	public: void phInertialCS::InitFromGeometry(float,class Vector3 const *,class phPolygon const *,int,class Matrix34 *)
 		0x476780	public: void phInertialCS::TetrahedronAngInertia(class Vector3 *,float *,float *,float *,float *,float *,float *)
 		0x476A00	public: void phInertialCS::Rotate(class Vector3 const &)
 		0x476A80	public: void phInertialCS::GetForce(float,class Vector3 *)
 		0x476AD0	public: void phInertialCS::GetTorque(float,class Vector3 *)
 		0x476B20	public: void phInertialCS::ClearInertialValues(void)
 		0x476B40	public: class Matrix34 phInertialCS::AddInertia(float,class Vector3 const &,class Vector3 const &)
 		0x476DD0	public: class Matrix34 phInertialCS::AddInertia(float,class Vector3 const &,class Matrix34 const &)
 		0x4770C0	public: class Matrix34 phInertialCS::SubtractInertia(float,class Vector3 const &,class Vector3 const &)
 		0x477120	public: class Matrix34 phInertialCS::SubtractInertia(float,class Vector3 const &,class Matrix34 const &)
 		0x477180	public: class Matrix34 phInertialCS::SubtractInertia(float,class Vector3 const &,class Vector3 const &,class phInertialCS *)
 		0x4772B0	public: class Matrix34 phInertialCS::SubtractInertia(float,class Vector3 const &,class Matrix34 const &,class phInertialCS *)
 		0x4773E0	public: class Matrix34 phInertialCS::FindPrincipalAxes(float,float,float)
 		0x477D60	public: class Vector3 phInertialCS::PrincipalAxis(float,float,float,float)
 		0x477DF0	public: void phInertialCS::Update(void)
 		0x477F40	public: void phInertialCS::UpdateOversample(float)
 		0x478040	public: void phInertialCS::UpdateOversampleDone(void)
 		0x478060	private: void phInertialCS::Update(float)
 		0x478680	public: void phInertialCS::MoveICS(void)
 		0x478700	public: void phInertialCS::CalcNetPush(class Vector3 const &)
 		0x478820	public: void phInertialCS::CalcNetTurn(class Vector3 const &)
 		0x478940	public: void phInertialCS::ApplyContactForce(class Vector3 const &,class Vector3 const &,class Matrix34 const &)
 		0x478B30	public: void phInertialCS::GetInertiaMatrix(class Matrix34 *)const 
 		0x478BA0	public: void phInertialCS::GetInertiaMatrix(class Vector3 const &,class Matrix34 *)const 
 		0x478C40	public: void phInertialCS::GetInverseInertiaMatrix(class Matrix34 *)const 
 		0x478CD0	public: void phInertialCS::GetInvMassMatrix(class Vector3 const &,class Matrix34 &)const 
 		0x478DC0	public: void phInertialCS::GetInvMassMatrix(class Vector3 const &,class Vector3 const &,class Matrix34 &)const 
 		0x478F40	public: void phInertialCS::GetLocalVelocity(class Vector3 const &,class Vector3 &)const 
 		0x478FD0	public: void phInertialCS::GetLocalFilteredVelocity(class Vector3 const &,class Vector3 &)const 
 		0x479020	public: void phInertialCS::GetOffsetVelocity(class Vector3 const &,class Vector3 &)const 
 		0x4790F0	public: void phInertialCS::GetLocalFilteredVelocity2(class Vector3 const &,class Vector3 &)const 
 		0x4791B0	public: void phInertialCS::GetLocalDisp(class Vector3 const &,class Vector3 &)const 
 		0x4791E0	public: void phInertialCS::GetLocalFilteredDisp(class Vector3 const &,class Vector3 &)const 
 		0x479240	public: void phInertialCS::GetCMFilteredVelocity(class Vector3 &)const 
 		0x4792A0	public: void phInertialCS::GetCMDisp(class Vector3 &)const 
 		0x4792F0	public: void phInertialCS::GetLocalAcceleration(class Vector3 const &,class Vector3 &)const 
 		0x479520	public: void Vector3::operator+=(class Vector3 &)
 		0x479550	public: phInertialCS::TerrainContact::TerrainContact(void)
 		0x479560	public: void Vector3::Dot3x3(class Matrix34 const &)
 		0x4795C0	public: void Vector3::Dot3x3Transpose(class Matrix34 const &)
 		0x479ED0	public: phBoundBox::phBoundBox(void)
 		0x47A020	public: phBoundBox::phBoundBox(class Vector3 const &)
 		0x47A160	public: phBoundBox::~phBoundBox(void)
 		0x47A180	public: virtual class phMaterial const * phBoundBox::GetMaterial(int)const 
 		0x47A1A0	public: void phBoundBox::SetSize(class Vector3 const &)
 		0x47A240	public: void phBoundBox::CreateOffset(class Vector3 const &)
 		0x47A270	public: void phBoundBox::ShiftCentroid(class Vector3 const &)
 		0x47A2B0	public: void phBoundBox::ScaleSize(class Vector3 const &)
 		0x47A300	public: void phBoundBox::SetQuickTestInfo(void)
 		0x47A3A0	public: bool phBoundBox::Load(char const *)
 		0x47A6B0	public: virtual class Vector3 const & phBoundBox::GetEdgeNormal(int,class Vector3 &)const 
 		0x47A6D0	public: int phBoundBox::FindImpactSphereToBox(class phBoundSphere const *,class Matrix34 const &,class Matrix34 const &,class phColliderBase *,class phColliderBase *,class phImpactBase *,class Vector3 const &,class Vector3 const &)const 
 		0x47AFE0	public: int phBoundBox::FindImpactsBoxToBox(class phBoundBox const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,int,class Vector3 const &)const 
 		0x47BA90	public: int phBoundBox::FindImpactsBoxToBoxOffset(class phBoundBox const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,int,class Vector3 const &)const 
 		0x47C5B0	j_nullsub_234
 		0x47C5C0	nullsub_234
 		0x47C5D0	private: static void phBoundBox::AddEdgeChecks(int,int,bool)
 		0x47C690	private: static void phBoundBox::AvoidEdgeChecks(int,int,bool)
 		0x47C710	private: static void phBoundBox::AvoidEdgeChecks(int,int)
 		0x47C790	private: static void phBoundBox::MakeTransformedCorners(class Vector3 const &,class Vector3 const &,bool)
 		0x47CAA0	private: static void phBoundBox::FindFaceDots(float,int *,int *)
 		0x47CB50	private: static void phBoundBox::RemoveFaceDotZero(void)
 		0x47CBD0	private: static bool phBoundBox::CheckFourFaceDotPattern(void)
 		0x47CC30	private: static bool phBoundBox::VerifyFaceDotPattern(void)
 		0x47CC80	private: static void phBoundBox::RemoveFifthFaceDotZero(void)
 		0x47CD30	private: static bool phBoundBox::UseThisImpact(class Vector3 const &,class Vector3 const &,float,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *)
 		0x47CE40	private: static void phBoundBox::BoxToBoxFaceImpactsOffset(class Vector3 const &,class Vector3 const &,class Vector3 const &,class phImpactBase *,int,bool,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *)
 		0x47E4A0	protected: void phBoundBox::BoxToBoxFaceImpacts(class Vector3 const &,class phImpactBase *,int,bool,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *)const 
 		0x47F9B0	public: virtual int phBoundBox::TestEdge(class phSegment &,class phIntersection *,int)const 
 		0x480010	public: virtual bool phBoundBox::TestProbe(class phSegment &,class phIntersection *,float)const 
 		0x480060	public: virtual bool phBoundBox::TestProbePoint(class phSegment &,class phIntersectionPoint *,float)const 
 		0x480080	public: virtual bool phBoundBox::TestAIPoint(class phSegment &,class phIntersectionPoint *)const 
 		0x4800A0	protected: bool phBoundBox::TestProbeSlave(class phSegment &,class phIntersectionPoint *,long *,float)const 
 		0x4805B0	public: static bool phBoundBox::ProbeVsBox(class Vector3 const &,class phSegment &,class phIntersectionPoint *,long *,float)
 		0x480AA0	public: void Vector3::Set(class Vector3 const &)
 		0x480AC0	public: void Vector3::Negate(class Vector3 const &)
 		0x480AE0	public: phBoundHotdog::phBoundHotdog(void)
 		0x480B20	public: phBoundHotdog::phBoundHotdog(float,float)
 		0x480B60	public: void phBoundHotdog::SetSize(float,float)
 		0x480BD0	public: phBoundHotdog::~phBoundHotdog(void)
 		0x480BE0	public: void phBoundHotdog::SetBoundingBox(float,float)
 		0x480C20	public: void phBoundHotdog::ScaleBoundingBox(float,float)
 		0x480C60	public: void phBoundHotdog::CalculateBoundingBox(void)
 		0x480CE0	public: void phBoundHotdog::CreateOffset(class Vector3 const &)
 		0x480D10	public: void phBoundHotdog::ShiftCentroid(class Vector3 const &)
 		0x480D50	public: virtual bool phBoundHotdog::TestProbePoint(class phSegment &,class phIntersectionPoint *,float)const 
 		0x480F10	public: virtual bool phBoundHotdog::TestAIPoint(class phSegment &,class phIntersectionPoint *)const 
 		0x4810A0	public: virtual int phBoundHotdog::TestEdge(class phSegment &,class phIntersection *,int)const 
 		0x4813A0	public: virtual bool phBoundHotdog::TestProbe(class phSegment &,class phIntersection *,float)const 
 		0x481570	public: virtual bool phBoundHotdog::TestSphere(class Vector3 const &,float,class Vector3 &,class Vector3 &,float &)const 
 		0x481810	public: bool phBoundHotdog::IsInsideHotdog(class Vector3 const &)const 
 		0x481900	public: int phBoundHotdog::SegmentToHotdogIntersections(class Vector3 const &,class Vector3 const &,float *,float *,float *,float *,int *,int *)const 
 		0x481E70	public: class Vector3 phBoundHotdog::FindHotdogIsectNormal(class Vector3 const &,int)const 
 		0x481F40	public: bool phBoundHotdog::FindImpactSphereToHotdog(class phBoundSphere const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,class Vector3 const &)const 
 		0x482440	public: int phBoundHotdog::FindImpactsHotdogToPoly(class phBoundPolygonal const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,int,class Vector3 const &,class Vector3 const &)const 
 		0x483880	public: int phBoundHotdog::FindImpactsHotdogToHotdog(class phBoundHotdog const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,int)const 
 		0x484080	public: bool phBoundHotdog::Load(char const *)
 		0x484420	public: void Vector3::AddScaled(class Vector3 const &,class Vector3 const &,float)
 		0x484450	public: virtual class phMaterial const * phBoundHotdog::GetMaterial(int)const 
 		0x484460	public: phBoundSphere::phBoundSphere(void)
 		0x484490	public: phBoundSphere::phBoundSphere(float)
 		0x484500	public: phBoundSphere::~phBoundSphere(void)
 		0x484510	public: void phBoundSphere::SetRadius(float)
 		0x484550	public: void phBoundSphere::ScaleRadius(float)
 		0x484590	public: void phBoundSphere::CreateOffset(class Vector3 const &)
 		0x4845C0	public: void phBoundSphere::ShiftCentroid(class Vector3 const &)
 		0x484660	public: bool phBoundSphere::Load(char const *)
 		0x4849E0	public: bool phBoundSphere::FindImpactSphereToSphere(class phBoundSphere const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,class Vector3 const &)const 
 		0x484BC0	public: virtual bool phBoundSphere::TestProbePoint(class phSegment &,class phIntersectionPoint *,float)const 
 		0x484D70	public: virtual bool phBoundSphere::TestAIPoint(class phSegment &,class phIntersectionPoint *)const 
 		0x484F10	public: virtual int phBoundSphere::TestEdge(class phSegment &,class phIntersection *,int)const 
 		0x485210	public: virtual bool phBoundSphere::TestProbe(class phSegment &,class phIntersection *,float)const 
 		0x4853E0	public: virtual bool phBoundSphere::TestSphere(class Vector3 const &,float,class Vector3 &,class Vector3 &,float &)const 
 		0x4854B0	public: virtual bool phBoundSphere::TestSphere(class Vector3 const &,float,class phImpactBase &)const 
 		0x4855D0	public: virtual class phMaterial const * phBoundSphere::GetMaterial(int)const 
 		0x4855E0	public: phBoundGeometry::phBoundGeometry(void)
 		0x485620	public: phBoundGeometry::~phBoundGeometry(void)
 		0x485670	public: void phBoundGeometry::Init(int,int,int,int)
 		0x485780	public: virtual void phBoundGeometry::PostLoadCompute(void)
 		0x4857AB	public: bool phBoundGeometry::Load(char const *,class Vector3 const *)
 		0x4860B9	public: bool phBoundGeometry::LoadBinary(char const *)
 		0x4862C9	public: void phBoundGeometry::ScaleSize(float,float,float)
 		0x4863A9	public: void phBoundGeometry::ShiftCentroid(class Vector3 const &)
 		0x4863F9	public: void phBoundGeometry::ComputeEdges(void)
 		0x486609	protected: static long phBoundGeometry::EdgeInList(int,int,long,class phHotEdge *)
 		0x486659	public: void phBoundGeometry::ComputeEdgeNums(void)
 		0x486739	public: void phBoundGeometry::ComputeEdgeNormals(void)
 		0x4867A9	public: void phBoundGeometry::ReComputeEdgeNormals(void)
 		0x486B89	public: void phBoundGeometry::SetQuickTestInfo(void)
 		0x486C39	public: void phBoundGeometry::CalculatePolyNormals(void)
 		0x486C69	public: bool phBoundGeometry::OverlapRegion(class Vector3 const *,int,float,float)
 		0x486D39	public: bool phBoundGeometry::GhostSection(class phBoundGeometry const *,class Vector3 const *,int,float,float)
 		0x4871A0	public: virtual class phMaterial const * phBoundGeometry::GetMaterial(int)const 
 		0x4871B0	public: phBound::phBound(int)
 		0x487200	public: void phBound::CalculateSphereFromBoundingBox(void)
 		0x4872A0	public: virtual void phBound::CenterBound(void)
 		0x4872B0	public: bool const phBound::IsOffset(void)const 
 		0x4872C0	public: void phBound::SetOffset(class Vector3 const &)
 		0x487320	public: void phBound::GetCenter(class Matrix34 const *,class Vector3 *)const 
 		0x4873A0	public: class Vector3 phBound::GetCenter(class Matrix34 const *)const 
 		0x487450	public: void phBound::SetPenetration(void)
 		0x4874D0	public: void phBound::SetFlexibility(float)
 		0x487500	public: static void phBound::GetFricElas(class phBound const *,class phIntersection const *,class phBound const *,class phIntersection const *,float *,float *)
 		0x487540	public: void phBound::GetFricElas(class phIntersection const *,float *,float *)const 
 		0x4875B0	public: int phBound::TestSegment(class phSegment &,class phIntersection *,int)const 
 		0x487630	public: int phBound::TestSegmentPoint(class phSegment &,class phIntersectionPoint *,int)const 
 		0x4876B0	public: virtual bool phBound::TestSphere(class Vector3 const &,float,class Vector3 &,class Vector3 &,float &)const 
 		0x4876C0	public: virtual bool phBound::TestSphere(class Vector3 const &,float,class phImpactBase &)const 
 		0x487730	public: virtual class Vector3 const & phBound::GetVertex(int)const 
 		0x487760	protected: static void phBoundPolygonal::BackupDispByPenetration(class Vector3 &,class Vector3 const &,float)
 		0x487840	public: float phBoundPolygonal::MaxDot(class Vector3 const &,class Matrix34 const &,class Vector3 &)const 
 		0x487910	public: float phBoundPolygonal::MinDot(class Vector3 const &,class Matrix34 const &,class Vector3 &)const 
 		0x487950	public: virtual void phBoundPolygonal::CenterBound(void)
 		0x4879A0	public: virtual bool phBoundPolygonal::TestSphere(class Vector3 const &,float,class Vector3 &,class Vector3 &,float &)const 
 		0x4879D0	public: int phBoundPolygonal::FindImpactsSphereToPoly(class phBoundSphere const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,int,class Vector3 const &,class Vector3 const &)const 
 		0x487DF0	public: virtual int phBoundPolygonal::TestBoundPolyPoly(class phBoundPolygonal const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phIntersection *,class phIntersection *,int,int *,int *,class Vector3 const &,bool)const 
 		0x487F00	public: virtual int phBoundPolygonal::TestBoundPolyPolyUseDot(class phBoundPolygonal const *,class phColliderBase *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phIntersection *,int,int *,float,class Vector3 const *,bool)const 
 		0x488250	public: void phBoundPolygonal::RewindSegments(bool,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 *,class Matrix34 *,int &,int &)const 
 		0x4882C0	public: void phBoundPolygonal::RewindSegments(bool,class Matrix34 const *,class Matrix34 const *,class Matrix34 *,class Matrix34 *,int &,int &)const 
 		0x488310	public: int phBoundPolygonal::GetNextSegment(class phSegment &,long *,class Matrix34 const *,class Matrix34 const *,int &,int &)const 
 		0x488500	public: int phBoundPolygonal::GetNextSegment(class phSegment &,long *,class Matrix34 const *,class Matrix34 const *,float,class Vector3 const *,unsigned char *,class Vector3 *,int &,int &)const 
 		0x488770	public: static void phBoundPolygonal::BackupAbyPenetration(class phSegment &)
 		0x488850	protected: static void phBoundPolygonal::MakeBsInside(class phIntersection *,int)
 		0x488960	protected: static void phBoundPolygonal::CheckSaveEdgeEdge(class phIntersection *,int,bool,bool,class Vector3 const &,class Vector3 const &,class Vector3 const &,float,float,bool,float,float)
 		0x488B00	protected: static bool phBoundPolygonal::GetCollideEdgePoly(class phIntersection const *,class Vector3 const &,class Matrix34 const &,class Matrix34 const &,class Vector3 const &,class Vector3 *,class Vector3 *,float *,int *,bool *)
 		0x4891D0	protected: int phBoundPolygonal::AddInteriorEdges(class phIntersection *,int,class phIntersection *,int,int)const 
 		0x489460	protected: static void phBoundPolygonal::GetNextEdgeIsect(int &,class phIntersection * &,bool)
 		0x489490	protected: static void phBoundPolygonal::DoEndPtSearch(class phBound const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,int,class phIntersection *,int,class phImpactBase * *,int &,bool)
 		0x489C30	protected: static void phBoundPolygonal::RetryVertPolyCollide(class phBound const *,class phColliderBase *,class phColliderBase *,class phIntersection *,int,class phImpactBase * *,int *,bool)
 		0x489DD0	public: int phBoundPolygonal::FindImpactsPolyToPoly(class phBoundPolygonal const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phIntersection *,class phIntersection *,class phImpactBase *,int,int,int *,int *)const 
 		0x48A0C0	protected: int phBoundPolygonal::FindImpacts(class phBound const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phIntersection *,class phIntersection *,int,int,class phImpactBase *,int)const 
 		0x48B230	protected: static void phBoundPolygonal::ResetVertNeedsH(class phIntersection *,class phIntersection *,bool,bool)
 		0x48B270	protected: static void phBoundPolygonal::ResetVertNeedsH(class phIntersection *,class phIntersection *,bool,bool,float)
 		0x48B300	public: virtual bool phBoundPolygonal::TestProbePoint(class phSegment &,class phIntersectionPoint *,float)const 
 		0x48B370	public: virtual bool phBoundPolygonal::TestAIPoint(class phSegment &,class phIntersectionPoint *)const 
 		0x48B3E0	public: virtual bool phBoundPolygonal::TestProbe(class phSegment &,class phIntersection *,float)const 
 		0x48B450	public: virtual int phBoundPolygonal::TestEdge(class phSegment &,class phIntersection *,int)const 
 		0x48B590	public: void phBoundPolygonal::GetAllSegments(float,struct phBoundPolygonal::DispSegment *,struct phBoundPolygonal::Segment *,class Matrix34 const &,class Matrix34 const &,float,class Vector3 const &,unsigned char *,class Vector4 *,int &,int &)const 
 		0x48B7A0	public: virtual int phBoundPolygonal::TestBoundPolyPolyUseDotSmall(class phBoundPolygonal const *,class phColliderBase *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phIntersection *,int *,float,class Vector3 const &,bool)const 
 		0x48C150	public: phBoundTerrain::phBoundTerrain(void)
 		0x48C1D0	public: phBoundTerrain::~phBoundTerrain(void)
 		0x48C270	public: void phBoundTerrain::SetHotEdges(bool)
 		0x48C2D0	public: virtual void phBoundTerrain::PostLoadCompute(void)
 		0x48C2E0	public: bool phBoundTerrain::Load(char const *)
 		0x48C690	public: bool phBoundTerrain::Save(char const *)
 		0x48C8A0	public: int phBoundTerrain::TestBoundTerrainPoly(class phBoundPolygonal const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phIntersection *,class phIntersection *,int,int *,int *,class Vector3 const &,bool)const 
 		0x48C960	public: int phBoundTerrain::TestBoundTerrainEdgesVsPoly(class phBoundPolygonal const *,class phColliderBase *,class Matrix34 const *,class phIntersection *,int,int *)const 
 		0x48CD00	public: int phBoundTerrain::TestBoundPolyTerrain(class phBoundPolygonal const *,class phColliderBase *,class Matrix34 const *,class Matrix34 const *,class phIntersection *,int,int *,class Vector3 const *,bool)const 
 		0x48D790	public: virtual bool phBoundTerrain::TestSphere(class Vector3 const &,float,class Vector3 &,class Vector3 &,float &)const 
 		0x48D9C0	public: void phBoundTerrain::InitPolyIterator(class Vector3 const &,float)const 
 		0x48DDC0	public: void phBoundTerrain::InitPolyIterator(class phSegment const &)const 
 		0x48E0C0	public: void phBoundTerrain::ClearPolyTouched(void)const 
 		0x48E100	public: virtual bool phBoundTerrain::TestAIPoint(class phSegment &,class phIntersectionPoint *)const 
 		0x48E200	public: virtual bool phBoundTerrain::TestProbePoint(class phSegment &,class phIntersectionPoint *,float)const 
 		0x48E310	public: virtual bool phBoundTerrain::TestProbe(class phSegment &,class phIntersection *,float)const 
 		0x48E480	public: virtual int phBoundTerrain::TestEdge(class phSegment &,class phIntersection *,int)const 
 		0x48E680	protected: void phBoundTerrain::CalculateBuckets(float,float,float,float)const 
 		0x48EF50	public: int phBoundTerrain::FindImpactsSphereToTerrain(class phBoundSphere const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,int,class Vector3 const &,class Vector3 const &)const 
 		0x48F440	public: int phBoundTerrain::FindImpactsHotdogToTerrain(class phBoundHotdog const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,int,class Vector3 const &,class Vector3 const &)const 
 		0x4901F0	public: static void phBoundTerrain::PackNormal(unsigned int &,class Vector4 const &)
 		0x490280	public: static void phBoundTerrain::UnpackNormal(class Vector4 &,unsigned int)
 		0x4902F0	public: phBoundTerrainLocal::phBoundTerrainLocal(void)
 		0x490310	public: int phBoundTerrainLocal::TestBoundTerrainPoly(class phBoundPolygonal const *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phIntersection *,class phIntersection *,int,int *,int *,class Vector3 const &,bool)const 
 		0x4903D0	public: int phBoundTerrainLocal::TestBoundTerrainEdgesVsPoly(class phBoundPolygonal const *,class phColliderBase *,class Matrix34 const *,class Matrix34 const *,class phIntersection *,int,int *)const 
 		0x4903F0	public: int phBoundTerrainLocal::TestBoundPolyTerrain(class phBoundPolygonal const *,class phColliderBase *,class Matrix34 const *,class Matrix34 const *,class Matrix34 const *,class phIntersection *,int,int *,class Vector3 const *,bool)const 
 		0x490400	public: int phBoundTerrainLocal::FindImpactsHotdogToTerrainLocal(class phBoundHotdog const *,class Matrix34 const *,class Matrix34 const *,class phColliderBase *,class phColliderBase *,class phImpactBase *,int,class Vector3 const &,class Vector3 const &)const 
 		0x4912C0	public: static void phBoundCollision::SegSegDistNorm(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 &,class Vector3 &,class Vector3 &,float &,int &)
 		0x491700	public: static void phBoundCollision::GetDisp(class Matrix34 const *,class Matrix34 const *,class Vector3 const &,class Vector3 &)
 		0x4917D0	public: static void phBoundCollision::SetPenetration(float)
 		0x4917F0	private: static int phBoundCollision::testNoOverlap(float const * const,float const * const)
 		0x491860	public: class Vector3 Vector3::operator-(class Vector3 const &)const 
 		0x4918A0	public: class Vector3 Vector3::operator/(float)const 
 		0x4918E0	class Vector3 operator*(float,class Vector3 const &)
 		0x491920	public: void phImpactBase::StartMakingNewImpact(float,class Vector3 const &,class Vector3 const &,class phColliderBase *,class phColliderBase *,class Matrix34 const *,int,int,int)
 		0x491A30	public: void phImpactBase::FinishMakingNewImpact(int,int,class phColliderBase *,class phColliderBase *,class phBound const *,class phBound const *,int)
 		0x491AB0	public: void phImpactBase::MakeNewImpact(class phColliderBase *,class phColliderBase *,class Vector3 const &,class Vector3 const &,float,class phBound const *,class phBound const *,int,int,int)
 		0x491B80	public: static bool phImpactBase::AddImpactSpherePlaneTest(class phImpactBase *,int *,class Vector3 const &,float)
 		0x491E20	public: static bool phImpactBase::AddImpactShaftPlaneTest(class phImpactBase *,int *,class Vector3 const &,float,class Vector3 const &)
 		0x492270	public: void phImpactBase::SetColliders(class phColliderBase *,class phColliderBase *)
 		0x492290	public: void phImpactBase::SetColliders(class phColliderBase *,class phColliderBase *,int,int)
 		0x4922B0	public: void phImpactBase::SetComponentA(int)
 		0x4922C0	public: void phImpactBase::SetComponentB(int)
 		0x4922D0	public: static void phImpactBase::SetColliders(class phColliderBase *,class phColliderBase *,class phImpactBase *,int)
 		0x492310	public: void phImpactBase::SwapColliders(void)
 		0x492360	public: static void phImpactBase::CullImpactList(class phImpactBase *,int *,class Vector3 const &)
 		0x4924C0	public: static bool phImpactBase::ImpactIsInList(int,int,int,class phImpactBase *,int)
 		0x4925A0	public: void phImpactBase::Reset(void)
 		0x4925D0	public: static bool phCollisionPrim::SphereToPolygonal(class Vector3 const &,float,class phBoundPolygonal const *,class Vector3 &,class Vector3 &,float &)
 		0x492770	public: static bool phCollisionPrim::SphereToPolygonal(class Vector3 const &,float,class phBoundPolygonal const *,class Matrix34 const &,class Vector3 &,class Vector3 &,float &)
 		0x492A00	public: static bool phCollisionPrim::SegmentToSphere(class Vector3 const &,float,class phSegment const &,class phIntersectionPoint *)
 		0x492C10	public: static bool phCollisionPrim::SegmentSphereTest(class Vector3 const &,float,class Vector3 const &,class Vector3 const &)
 		0x492D00	public: static bool phCollisionPrim::SegmentSphereTest(class Vector3 const &,float,class phSegment const &)
 		0x492E00	public: static bool phCollisionPrim::SegmentSphereTest(float,class phSegment const &)
 		0x492F00	public: static bool phCollisionPrim::SegmentSphereTest(float,class Vector3 const &,class Vector3 const &)
 		0x492FF0	public: phMaterial::phMaterial(void)
 		0x493050	public: void phMaterial::SetName(char const *)
 		0x493070	public: void phMaterial::Load(class datAsciiTokenizer &)
 		0x493160	public: virtual void phMaterial::Save(class datAsciiTokenizer &)
 		0x493270	public: virtual void phMaterial::Copy(class phMaterial const &)
 		0x4932A0	public: void phMaterial::LoadBinary(class Stream *)
 		0x493340	public: virtual void phMaterial::SaveBinary(class Stream *)
 		0x493420	public: static class phMaterialMgr & phMaterialMgr::CreateInstance(int)
 		0x4934A0	protected: phMaterialMgr::phMaterialMgr(void)
 		0x4934E0	protected: phMaterialMgr::phMaterialMgr(class phMaterial *,int)
 		0x4935C0	public: phMaterialMgr::~phMaterialMgr(void)
 		0x493640	public: class phMaterial * phMaterialMgr::Find(char const *)
 		0x493660	public: void phMaterialMgr::AddToTable(class phMaterial *)
 		0x493680	public: bool phMaterialMgr::LoadTable(char const *)
 		0x493700	public: virtual class phMaterial * phMaterialMgr::Load(class datAsciiTokenizer *)
 		0x493780	public: virtual class phMaterial * phMaterialMgr::Load(class Stream *)
 		0x493800	public: void phMaterialMgr::Save(class phMaterial *,class datAsciiTokenizer *)
 		0x493840	public: char const * phMaterialMgr::FindNameOfIndex(int)
 		0x493870	public: int phMaterialMgr::FindIndexOfName(char const *)
 		0x4938E0	public: phPolygon::phPolygon(void)
 		0x493910	public: void phPolygon::InitTriangle(unsigned short,unsigned short,unsigned short,class Vector3 const *)
 		0x493940	public: void phPolygon::InitQuad(unsigned short,unsigned short,unsigned short,unsigned short,class Vector3 const *)
 		0x493970	public: void phPolygon::Rotate(void)
 		0x493A40	public: void phPolygon::CalculateNormal(class Vector3 const *)
 		0x493C00	protected: void phPolygon::ComputeEdgeNormalCross(class Vector4 *,class Vector3 const *)
 		0x493D40	public: int phPolygon::TestSegmentDirected(class Vector3 const *,class phSegment const &,class phIntersectionPoint *,float)const 
 		0x4940D0	public: int phPolygon::TestSegmentUndirected(class Vector3 const *,class phSegment const &,class phIntersectionPoint *,float,float)const 
 		0x4944B0	public: int phPolygon::DetectSegmentDirected(class Vector3 const *,class Vector3 const &,class Vector3 const &)const 
 		0x494780	public: int phPolygon::DetectSegmentUndirected(class Vector3 const *,class Vector4 const &,class Vector4 const &)const 
 		0x494A70	protected: static bool phPolygon::SegEdgeCheckUndirected(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector4 const &,class Vector4 const &)
 		0x494B30	protected: static bool phPolygon::SegEdgeCheckDirected(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector4 const &,class Vector4 const &)
 		0x494C00	public: void Vector3::Lerp(float,class Vector3 const &,class Vector3 const &)
 		0x494C40	public: void Vector4::Subtract(class Vector3 const &,class Vector3 const &)
 		0x494C70	public: float Vector4::Dot3(class Vector4 const &)const 
 		0x494C90	public: void Vector4::Cross(class Vector4 const &,class Vector4 const &)
 		0x494CE0	public: void phIntersectionPoint::Transform(class Matrix34 const *)
 		0x494D90	public: void phIntersectionPoint::Set(class Vector3 const &,class Vector3 const &,float,float,unsigned char)
 		0x494DE0	void AngleToMatrix(class Vector3 const &,class Matrix34 *)
 		0x494EE0	void QuaternionToMatrix(class Quaternion const &,class Matrix34 *)
 		0x494FB0	class Matrix34 CreateRotatedMatrix(class Vector3 const &,class Vector3 const &)
 		0x495060	void RotateMatrix(class Matrix34 *,class Vector3 const &)
 		0x4950E0	void ReOrderVerts(class Vector3 *,float *)
 		0x495170	bool VertOrderIsOK(class Vector3 const *)
 		0x495220	float CubeRoot(float)
 		0x495270	float ArcTangent(float,float)
 		0x4952D0	int RealQuadratic(float,float,float *,float *,float)
 		0x495350	int RealCubic(float,float,float,float *,float *,float *,float)
 		0x495520	int RealQuartic(float,float,float,float,float *,float *,float *,float *,float)
 		0x495A40	int FindTValuesLineToCircle(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,float,float *,class Vector3 *,float *,float *,class Vector3 *,float *)
 		0x495D60	float FindHomingAccel(float,float,float,float,float)
 		0x495DE0	class Vector3 FindHomingAccel3D(float,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &)
 		0x495E80	class Vector3 FindHomingAngAccel(class Vector3 const &,class Vector3 const &,float,float)
 		0x495FF0	class Vector3 FindHomingAngAccel3D(float,float,class Matrix34 const &,class Vector3 const &,class Matrix34 const &,class Vector3 const &)
 		0x496230	public: void Matrix33::Set(class Matrix33 const &)
 		0x496270	public: void Matrix33::Add(class Matrix33 const &)
 		0x4962D0	public: void Matrix33::Add(class Matrix33 const &,class Matrix33 const &)
 		0x496330	public: void Matrix33::Subtract(class Matrix33 const &)
 		0x496390	public: void Matrix33::Subtract(class Matrix33 const &,class Matrix33 const &)
 		0x4963F0	public: bool Matrix33::IsZero(void)const 
 		0x496490	public: void Matrix33::Dot(class Matrix33 const &)
 		0x4965B0	public: void Matrix33::Dot(class Matrix33 const &,class Matrix33 const &)
 		0x4966A0	public: void Matrix33::DotCrossProdMtx(class Vector3 const &)
 		0x496750	public: void Matrix33::CrossProduct(class Vector3 const &)
 		0x496790	public: void Matrix33::Diagonal(float)
 		0x4967C0	public: void Matrix33::Diagonal(class Vector3 const &)
 		0x4967F0	public: void Matrix33::Negate(void)
 		0x496840	public: void Matrix33::Transpose(void)
 		0x496870	public: void Matrix33::Transpose(class Matrix33 const &)
 		0x4968B0	public: void Matrix33::Inverse(void)
 		0x4969D0	public: void Matrix33::Inverse(class Matrix33 const &)
 		0x496A00	public: void Matrix66::Set(class Matrix66 const &)
 		0x496A20	public: void Matrix66::Set(class Matrix33 const &,class Matrix33 const &,class Matrix33 const &,class Matrix33 const &)
 		0x496A60	public: void Matrix66::Add(class Matrix66 const &)
 		0x496AA0	public: void Matrix66::Add(class Matrix66 const &,class Matrix66 const &)
 		0x496AF0	public: void Matrix66::Subtract(class Matrix66 const &)
 		0x496B30	public: void Matrix66::Subtract(class Matrix66 const &,class Matrix66 const &)
 		0x496B80	public: void Matrix66::Dot(class Matrix66 const &)
 		0x496C70	public: void Matrix66::Transpose(void)
 		0x496CC0	public: void Matrix66::Transpose(class Matrix66 const &)
 		0x496D00	public: void Matrix66::Inverse(void)
 		0x496D30	public: void Matrix66::Inverse(class Matrix66 const &)
 		0x496ED0	j_nullsub_235
 		0x496EE0	nullsub_235
 		0x496EF0	j_nullsub_236
 		0x496F00	nullsub_236
 		0x496F10	public: static int phConvexPoly::ConvexPolyIntersect(int,class Vector2 const *,int,class Vector2 const *,struct phConvexPoly::Data *)
 		0x497630	public: static void phConvexPoly::PrecomputeRays(int,class Vector2 const *,class Vector2 *,float *)
 		0x4976A0	public: static void phConvexPoly::AdvanceV(void)
 		0x497730	public: static void phConvexPoly::GetvHeadOut(void)
 		0x4977D0	public: static void phConvexPoly::GetuHeadOut(void)
 		0x497870	public: static void phConvexPoly::GetuTailOut(void)
 		0x4978F0	public: static void phConvexPoly::RecordEE(void)
 		0x4979D0	public: static void phConvexPoly::RecordUTail(void)
 		0x4979E0	public: static void phConvexPoly::RecordVTail(void)
 		0x497A00	public: static void phConvexPoly::RecordTail(bool)
 		0x497AC0	public: static void phConvexPoly::RecordNoIsect(int)
 		0x497AF0	public: static void phConvexPoly::RecordInteriorCollides(bool)
 		0x497B70	void InstallJPEGSupport(void)
 		0x497B90	gfxLoadJPEGImageCB
 		0x497BC0	void UnInstallJPEGSupport(void)
 		0x497BE0	class gfxImage * gfxLoadJPEGImage(char const *,bool)
 		0x497D10	void jpeg_CreateDecompress(struct jpeg_decompress_struct *,int,unsigned int)
 		0x497DF0	void jpeg_destroy_decompress(struct jpeg_decompress_struct *)
 		0x497E10	void jpeg_abort_decompress(struct jpeg_decompress_struct *)
 		0x497E30	int jpeg_read_header(struct jpeg_decompress_struct *,unsigned char)
 		0x497EB0	int jpeg_consume_input(struct jpeg_decompress_struct *)
 		0x497F80	void default_decompress_parms(struct jpeg_decompress_struct *)
 		0x498130	unsigned char jpeg_input_complete(struct jpeg_decompress_struct *)
 		0x498180	unsigned char jpeg_has_multiple_scans(struct jpeg_decompress_struct *)
 		0x4981D0	unsigned char jpeg_finish_decompress(struct jpeg_decompress_struct *)
 		0x498290	unsigned char jpeg_start_decompress(struct jpeg_decompress_struct *)
 		0x498330	unsigned char output_pass_setup(struct jpeg_decompress_struct *)
 		0x4983A0	unsigned int jpeg_read_scanlines(struct jpeg_decompress_struct *,unsigned char * *,unsigned int)
 		0x498440	unsigned int jpeg_read_raw_data(struct jpeg_decompress_struct *,unsigned char * * *,unsigned int)
 		0x498500	void jpeg_stdio_src(struct jpeg_decompress_struct *,class Stream *)
 		0x498570	void init_source(struct jpeg_decompress_struct *)
 		0x498580	unsigned char fill_input_buffer(struct jpeg_decompress_struct *)
 		0x4985F0	void skip_input_data(struct jpeg_decompress_struct *,long)
 		0x498630	void term_source(struct jpeg_decompress_struct *)
 		0x498640	struct jpeg_error_mgr * jpeg_std_error(struct jpeg_error_mgr *)
 		0x498690	void error_exit(struct jpeg_common_struct *)
 		0x4986B0	void output_message(struct jpeg_common_struct *)
 		0x4986F0	void emit_message(struct jpeg_common_struct *,int)
 		0x498730	void format_message(struct jpeg_common_struct *,char *)
 		0x4987E0	void reset_error_mgr(struct jpeg_common_struct *)
 		0x498800	void jinit_input_controller(struct jpeg_decompress_struct *)
 		0x498890	void per_scan_setup(struct jpeg_decompress_struct *)
 		0x498A40	void latch_quant_tables(struct jpeg_decompress_struct *)
 		0x498AF0	void finish_input_pass(struct jpeg_decompress_struct *)
 		0x498B10	int consume_markers(struct jpeg_decompress_struct *)
 		0x498BE0	void initial_setup(struct jpeg_decompress_struct *)
 		0x498DD0	void reset_input_controller(struct jpeg_decompress_struct *)
 		0x498E10	unsigned char jpeg_resync_to_restart(struct jpeg_decompress_struct *,int)
 		0x498F10	unsigned char next_marker(struct jpeg_decompress_struct *)
 		0x499030	void jinit_marker_reader(struct jpeg_decompress_struct *)
 		0x4990B0	unsigned char get_interesting_appn(struct jpeg_decompress_struct *)
 		0x4991F0	void examine_app0(struct jpeg_decompress_struct *,unsigned char *,unsigned int,long)
 		0x499470	void examine_app14(struct jpeg_decompress_struct *,unsigned char *,unsigned int,long)
 		0x499550	unsigned char skip_variable(struct jpeg_decompress_struct *)
 		0x499600	int read_markers(struct jpeg_decompress_struct *)
 		0x499950	unsigned char get_soi(struct jpeg_decompress_struct *)
 		0x499A10	unsigned char get_sof(struct jpeg_decompress_struct *,unsigned char,unsigned char)
 		0x499D50	unsigned char get_sos(struct jpeg_decompress_struct *)
 		0x49A080	unsigned char get_dht(struct jpeg_decompress_struct *)
 		0x49A3E0	unsigned char get_dqt(struct jpeg_decompress_struct *)
 		0x49A690	unsigned char get_dri(struct jpeg_decompress_struct *)
 		0x49A790	unsigned char first_marker(struct jpeg_decompress_struct *)
 		0x49A840	unsigned char read_restart_marker(struct jpeg_decompress_struct *)
 		0x49A8D0	void reset_marker_reader(struct jpeg_decompress_struct *)
 		0x49A900	void jpeg_set_marker_processor(struct jpeg_decompress_struct *,int,unsigned char (__cdecl*)(struct jpeg_decompress_struct *))
 		0x49A960	void jinit_memory_mgr(struct jpeg_common_struct *)
 		0x49AA90	void * alloc_small(struct jpeg_common_struct *,int,unsigned int)
 		0x49ABD0	void out_of_memory(struct jpeg_common_struct *,int)
 		0x49AC00	void * alloc_large(struct jpeg_common_struct *,int,unsigned int)
 		0x49ACA0	unsigned char * * alloc_sarray(struct jpeg_common_struct *,int,unsigned int,unsigned int)
 		0x49AD40	short (* * alloc_barray(struct jpeg_common_struct *,int,unsigned int,unsigned int))[64]
 		0x49AE00	struct jvirt_sarray_control * request_virt_sarray(struct jpeg_common_struct *,int,unsigned char,unsigned int,unsigned int,unsigned int)
 		0x49AE70	struct jvirt_barray_control * request_virt_barray(struct jpeg_common_struct *,int,unsigned char,unsigned int,unsigned int,unsigned int)
 		0x49AEE0	void realize_virt_arrays(struct jpeg_common_struct *)
 		0x49B080	unsigned char * * access_virt_sarray(struct jpeg_common_struct *,struct jvirt_sarray_control *,unsigned int,unsigned int,unsigned char)
 		0x49B1D0	void do_sarray_io(struct jpeg_common_struct *,struct jvirt_sarray_control *,unsigned char)
 		0x49B280	short (* * access_virt_barray(struct jpeg_common_struct *,struct jvirt_barray_control *,unsigned int,unsigned int,unsigned char))[64]
 		0x49B3D0	void do_barray_io(struct jpeg_common_struct *,struct jvirt_barray_control *,unsigned char)
 		0x49B480	void free_pool(struct jpeg_common_struct *,int)
 		0x49B590	void self_destruct(struct jpeg_common_struct *)
 		0x49B5D0	void jpeg_abort(struct jpeg_common_struct *)
 		0x49B610	void jpeg_destroy(struct jpeg_common_struct *)
 		0x49B640	struct JQUANT_TBL * jpeg_alloc_quant_table(struct jpeg_common_struct *)
 		0x49B660	struct JHUFF_TBL * jpeg_alloc_huff_table(struct jpeg_common_struct *)
 		0x49B680	void jpeg_calc_output_dimensions(struct jpeg_decompress_struct *)
 		0x49B730	unsigned char use_merged_upsample(struct jpeg_decompress_struct *)
 		0x49B740	void jinit_master_decompress(struct jpeg_decompress_struct *)
 		0x49B780	void master_selection(struct jpeg_decompress_struct *)
 		0x49B910	void prepare_range_limit_table(struct jpeg_decompress_struct *)
 		0x49B990	void prepare_for_output_pass(struct jpeg_decompress_struct *)
 		0x49BAD0	void finish_output_pass(struct jpeg_decompress_struct *)
 		0x49BB00	long jdiv_round_up(long,long)
 		0x49BB20	long jround_up(long,long)
 		0x49BB40	void jcopy_sample_rows(unsigned char * *,int,unsigned char * *,int,int,unsigned int)
 		0x49BB90	void jcopy_block_row(short (*)[64],short (*)[64],unsigned int)
 		0x49BBC0	void jzero_far(void *,unsigned int)
 		0x49BBE0	void * jpeg_get_small(struct jpeg_common_struct *,unsigned int)
 		0x49BC00	void jpeg_free_small(struct jpeg_common_struct *,void *,unsigned int)
 		0x49BC20	void * jpeg_get_large(struct jpeg_common_struct *,unsigned int)
 		0x49BC40	void jpeg_free_large(struct jpeg_common_struct *,void *,unsigned int)
 		0x49BC60	long jpeg_mem_available(struct jpeg_common_struct *,long,long,long)
 		0x49BC70	void jpeg_open_backing_store(struct jpeg_common_struct *,struct backing_store_struct *,long)
 		0x49BC90	long jpeg_mem_init(struct jpeg_common_struct *)
 		0x49BCA0	void jpeg_mem_term(struct jpeg_common_struct *)
 		0x49BCB0	void jinit_d_main_controller(struct jpeg_decompress_struct *,unsigned char)
 		0x49BD90	void alloc_funny_pointers(struct jpeg_decompress_struct *)
 		0x49BE50	void start_pass_main(struct jpeg_decompress_struct *,enum J_BUF_MODE)
 		0x49BEC0	void make_funny_pointers(struct jpeg_decompress_struct *)
 		0x49C000	void process_data_simple_main(struct jpeg_decompress_struct *,unsigned char * *,unsigned int *,unsigned int)
 		0x49C080	void process_data_context_main(struct jpeg_decompress_struct *,unsigned char * *,unsigned int *,unsigned int)
 		0x49C1C0	void set_wraparound_pointers(struct jpeg_decompress_struct *)
 		0x49C2C0	void set_bottom_pointers(struct jpeg_decompress_struct *)
 		0x49C370	void jinit_d_coef_controller(struct jpeg_decompress_struct *,unsigned char)
 		0x49C400	void start_input_pass(struct jpeg_decompress_struct *)
 		0x49C420	void start_iMCU_row(struct jpeg_decompress_struct *)
 		0x49C480	void start_output_pass(struct jpeg_decompress_struct *)
 		0x49C4A0	int decompress_onepass(struct jpeg_decompress_struct *,unsigned char * * *)
 		0x49C6D0	int dummy_consume_data(struct jpeg_decompress_struct *)
 		0x49C6E0	void jpeg_make_d_derived_tbl(struct jpeg_decompress_struct *,unsigned char,int,struct d_derived_tbl * *)
 		0x49C9A0	unsigned char jpeg_fill_bit_buffer(struct bitread_working_state *,long,int,int)
 		0x49CAC0	int jpeg_huff_decode(struct bitread_working_state *,long,int,struct d_derived_tbl *,int)
 		0x49CBB0	void jinit_huff_decoder(struct jpeg_decompress_struct *)
 		0x49CC00	void start_pass_huff_decoder(struct jpeg_decompress_struct *)
 		0x49CD60	unsigned char decode_mcu(struct jpeg_decompress_struct *,short (* *)[64])
 		0x49D160	unsigned char process_restart(struct jpeg_decompress_struct *)
 		0x49D1F0	void jinit_inverse_dct(struct jpeg_decompress_struct *)
 		0x49D280	void start_pass(struct jpeg_decompress_struct *)
 		0x49D450	void jinit_d_post_controller(struct jpeg_decompress_struct *,unsigned char)
 		0x49D4D0	void start_pass_dpost(struct jpeg_decompress_struct *,enum J_BUF_MODE)
 		0x49D550	void post_process_1pass(struct jpeg_decompress_struct *,unsigned char * * *,unsigned int *,unsigned int,unsigned char * *,unsigned int *,unsigned int)
 		0x49D5D0	void jinit_upsampler(struct jpeg_decompress_struct *)
 		0x49D7D0	void start_pass_upsample(struct jpeg_decompress_struct *)
 		0x49D7F0	void sep_upsample(struct jpeg_decompress_struct *,unsigned char * * *,unsigned int *,unsigned int,unsigned char * *,unsigned int *,unsigned int)
 		0x49D8F0	void fullsize_upsample(struct jpeg_decompress_struct *,struct jpeg_component_info *,unsigned char * *,unsigned char * * *)
 		0x49D900	void noop_upsample(struct jpeg_decompress_struct *,struct jpeg_component_info *,unsigned char * *,unsigned char * * *)
 		0x49D910	void int_upsample(struct jpeg_decompress_struct *,struct jpeg_component_info *,unsigned char * *,unsigned char * * *)
 		0x49DA10	void h2v1_upsample(struct jpeg_decompress_struct *,struct jpeg_component_info *,unsigned char * *,unsigned char * * *)
 		0x49DA70	void h2v2_upsample(struct jpeg_decompress_struct *,struct jpeg_component_info *,unsigned char * *,unsigned char * * *)
 		0x49DB00	void h2v1_fancy_upsample(struct jpeg_decompress_struct *,struct jpeg_component_info *,unsigned char * *,unsigned char * * *)
 		0x49DBC0	void h2v2_fancy_upsample(struct jpeg_decompress_struct *,struct jpeg_component_info *,unsigned char * *,unsigned char * * *)
 		0x49DD10	void jinit_color_deconverter(struct jpeg_decompress_struct *)
 		0x49DEE0	void build_ycc_rgb_table(struct jpeg_decompress_struct *)
 		0x49DFB0	void ycc_rgb_convert(struct jpeg_decompress_struct *,unsigned char * * *,unsigned int,unsigned char * *,int)
 		0x49E0D0	void null_convert(struct jpeg_decompress_struct *,unsigned char * * *,unsigned int,unsigned char * *,int)
 		0x49E160	void grayscale_convert(struct jpeg_decompress_struct *,unsigned char * * *,unsigned int,unsigned char * *,int)
 		0x49E190	void gray_rgb_convert(struct jpeg_decompress_struct *,unsigned char * * *,unsigned int,unsigned char * *,int)
 		0x49E1F0	void ycck_cmyk_convert(struct jpeg_decompress_struct *,unsigned char * * *,unsigned int,unsigned char * *,int)
 		0x49E340	void start_pass_dcolor(struct jpeg_decompress_struct *)
 		0x49E350	void jpeg_idct_islow(struct jpeg_decompress_struct *,struct jpeg_component_info *,short *,unsigned char * *,unsigned int)
 		0x49E900	void jpeg_idct_ifast(struct jpeg_decompress_struct *,struct jpeg_component_info *,short *,unsigned char * *,unsigned int)
 		0x49ED70	void jpeg_idct_float(struct jpeg_decompress_struct *,struct jpeg_component_info *,short *,unsigned char * *,unsigned int)
 		0x49F150	public: string::string(void)
 		0x49F180	public: class string string::operator+(char const *)const 
 		0x49F2B0	class string operator+(char const *,class string const &)
 		0x49F3E0	public: void string::operator+=(char const *)
 		0x49F4C0	public: void string::operator+=(char)
 		0x49F560	public: class string string::operator-(char const *)const 
 		0x49F6D0	public: void string::operator-=(char const *)
 		0x49F790	public: void string::MinusEqual(char)
 		0x49F8E0	public: int string::Contains(class string &)const 
 		0x49F970	public: void string::SaveName(class string const &,int,class string const &,class string const &)
 		0x49FB30	public: int string::FindFile(class string const &,int,class string const &,class string const &)
 		0x49FEB0	public: int string::FileExists(void)const 
 		0x49FEE0	public: void string::DirFileExt(class string &,class string &,class string &)const 
 		0x4A0100	public: int string::CommaFile(void)const 
 		0x4A02E0	public: class string string::FileName(void)const 
 		0x4A0460	public: class string string::Extension(void)const 
 		0x4A0580	public: void string::ChangeExtension(class string const &)
 		0x4A0730	public: void string::RemoveExtension(void)
 		0x4A0760	public: void string::ExpandEnvs(void)
 		0x4A0910	public: class string string::SubString(int)const 
 		0x4A0A20	public: int string::NumSubStrings(void)const 
 		0x4A0A60	public: int string::IsNumeric(void)const 
 		0x4A0A90	public: void string::operator=(char const *)
 		0x4A0B00	public: class string string::operator+(class string const &)const 
 		0x4A0B70	public: asRoot::asRoot(void)
 		0x4A0BE0	public: void asRoot::Init(bool)
 		0x4A0C00	public: virtual void asRoot::Update(void)
 		0x4A0C40	public: virtual void asRoot::Reset(void)
 		0x4A0C50	public: void asRoot::Quit(void)
 		0x4A0C60	public: bool asRoot::IsPaused(void)
 		0x4A0C70	public: void asRoot::TogglePause(void)
 		0x4A0C80	public: void asRoot::SetPause(bool)
 		0x4A0C90	public: virtual asRoot::~asRoot(void)
 		0x4A0CA0	public: virtual void * asRoot::`scalar deleting destructor'(unsigned int)
 		0x4A0CD0	public: virtual char * asRoot::GetClassName(void)
 		0x4A0CE0	public: asNode::asNode(void)
 		0x4A0D00	public: virtual asNode::~asNode(void)
 		0x4A0D70	public: void asNode::SetName(char const *)
 		0x4A0DA0	public: virtual char const * asNode::GetDirName(void)
 		0x4A0DB0	public: virtual void asNode::Update(void)
 		0x4A0DD0	public: virtual void asNode::UpdatePaused(void)
 		0x4A0E10	public: virtual void asNode::Reset(void)
 		0x4A0E30	public: virtual void asNode::ResChange(int,int)
 		0x4A0E60	public: int asNode::AddChild(class asNode *)
 		0x4A0EE0	public: int asNode::InsertChild(int,class asNode *)
 		0x4A0F50	public: int asNode::RemoveChild(int)
 		0x4A0FD0	public: int asNode::RemoveChild(class asNode *)
 		0x4A1010	public: void asNode::RemoveAllChildren(void)
 		0x4A1030	public: class asNode * asNode::GetChild(int)
 		0x4A1060	public: class asNode * asNode::GetNext(void)
 		0x4A1070	public: class asNode * asNode::GetLastChild(void)
 		0x4A10A0	public: int asNode::NumChildren(void)
 		0x4A10C0	public: void asNode::SwitchTo(int)
 		0x4A1120	public: virtual bool asNode::Load(void)
 		0x4A11D0	public: virtual bool asNode::Save(void)
 		0x4A1260	public: virtual void * asNode::`vector deleting destructor'(unsigned int)
 		0x4A1290	public: asCullManager::asCullManager(int,int)
 		0x4A1370	public: virtual asCullManager::~asCullManager(void)
 		0x4A13F0	public: virtual void asCullManager::Reset(void)
 		0x4A1440	protected: void asCullManager::DisplayVersionString(void)
 		0x4A1450	public: virtual void asCullManager::Update(void)
 		0x4A1580	public: virtual void asCullManager::DeclareCamera(class asCamera *)
 		0x4A15B0	public: virtual void asCullManager::DeclareCullable(class asCullable *)
 		0x4A1600	public: virtual void asCullManager::DeclareCullable2D(class asCullable *)
 		0x4A1640	public: virtual void asCullManager::DeclareCullable2DFG(class asCullable *)
 		0x4A1680	public: void asCullManager::DeclareBitmap(class asCullable *,class gfxBitmap *)
 		0x4A1690	public: virtual void * asCullManager::`vector deleting destructor'(unsigned int)
 		0x4A16C0	public: eqEventHandler::eqEventHandler(void)
 		0x4A1700	public: virtual eqEventHandler::~eqEventHandler(void)
 		0x4A1730	public: int eqEventHandler::BeginGfx(int,int,int)
 		0x4A1740	public: void eqEventHandler::EndGfx(void)
 		0x4A1750	public: void eqEventHandler::RestoreApp(void)
 		0x4A1760	public: void eqEventHandler::MinimizeApp(int)
 		0x4A1770	public: void eqEventHandler::SetActive(int)
 		0x4A1780	public: void eqEventHandler::ClearActive(int)
 		0x4A1790	public: void eqEventHandler::Update(void)
 		0x4A17C2	IO_EVENT_DESTROY
 		0x4A182A	IO_EVENT_CREATE
 		0x4A1888	IO_EVENT_LBUTTONUP
 		0x4A18E6	IO_EVENT_RBUTTONDOWN
 		0x4A1944	IO_EVENT_RBUTTONUP
 		0x4A19A2	IO_EVENT_MBUTTONDOWN
 		0x4A1A00	IO_EVENT_MBUTTONUP
 		0x4A1A5E	IO_EVENT_KEYDOWN
 		0x4A1AFD	IO_EVENT_CHAR
 		0x4A1B41	IO_EVENT_INPUT
 		0x4A1D60	public: static char * eqEventHandler::EKeyName(int)
 		0x4A2030	public: void eqEventHandler::AddClient(class eqEventMonitor *)
 		0x4A2090	public: void eqEventHandler::RemoveClient(class eqEventMonitor *)
 		0x4A20D0	public: eqEventMonitor::eqEventMonitor(void)
 		0x4A20F0	public: virtual eqEventMonitor::~eqEventMonitor(void)
 		0x4A2110	public: virtual void eqEventMonitor::Mouse(void *,int,int,int,int,int,int,int)
 		0x4A2190	public: virtual void eqEventMonitor::Keyboard(void *,int,int,int,int)
 		0x4A2210	public: virtual void * eqEventHandler::`vector deleting destructor'(unsigned int)
 		0x4A2240	public: virtual void * eqEventMonitor::`scalar deleting destructor'(unsigned int)
 		0x4A2270	public: asUnderlay::asUnderlay(void)
 		0x4A2280	public: virtual asUnderlay::~asUnderlay(void)
 		0x4A2290	public: void asUnderlay::SetBitmap(class gfxBitmap *)
 		0x4A22A0	public: void asUnderlay::AddRef(void)
 		0x4A22B0	public: virtual void asUnderlay::Cull(void)
 		0x4A22E0	public: virtual asCamera::~asCamera(void)
 		0x4A2340	public: asCamera::asCamera(void)
 		0x4A24A0	public: virtual void asCamera::Update(void)
 		0x4A2650	public: void asCamera::SetClipArea(float,float,float,float)
 		0x4A2790	public: void asCamera::SetLighting(int)
 		0x4A27E0	public: void asCamera::SetWorld(class Matrix34 &)
 		0x4A27F0	public: void asCamera::GetNearClip(class Vector3 *,class Matrix34 &,enum asCamera::kNearClip)
 		0x4A2D60	public: void asCamera::DrawBegin(void)
 		0x4A2D70	public: void asCamera::DrawEnd(void)
 		0x4A2DD0	public: void asCamera::SetViewport(float,float,float,float,int)
 		0x4A2E50	public: void asCamera::SetView(float,float,float,float)
 		0x4A2EC0	public: void asCamera::SetFog(float,float,float,float)
 		0x4A2EF0	public: void asCamera::SetUnderlay(char *)
 		0x4A2F30	public: void asCamera::SetUnderlayCB(class gfxBitmap *,class datCallback *)
 		0x4A2F60	public: int asCamera::GetViewportWidth(void)
 		0x4A2F70	public: int asCamera::GetViewportHeight(void)
 		0x4A2F80	public: void asCamera::FadeOut(float,int)
 		0x4A2FE0	public: void asCamera::FadeIn(float,int)
 		0x4A3040	public: float asCamera::SphereVisible(class Vector3 const &,float,float *)
 		0x4A3210	public: void asCamera::SetAmbient(class Vector3 const &)
 		0x4A3220	public: void asCamera::SetMonochrome(int)
 		0x4A3230	private: void asCamera::Regen(void)
 		0x4A3240	public: virtual void * asUnderlay::`scalar deleting destructor'(unsigned int)
 		0x4A3270	public: virtual void * asCamera::`vector deleting destructor'(unsigned int)
 		0x4A32F0	public: asLinearCS::asLinearCS(void)
 		0x4A3370	public: virtual void asLinearCS::Update(void)
 		0x4A3400	public: virtual void asLinearCS::Cull(void)
 		0x4A3410	public: virtual void * asLinearCS::`vector deleting destructor'(unsigned int)
 		0x4A3440	public: virtual void asCullable::Cull(void)
 		0x4A3450	public: eqEventQ::eqEventQ(int)
 		0x4A34D0	public: virtual eqEventQ::~eqEventQ(void)
 		0x4A3540	public: virtual void eqEventQ::Mouse(void *,int,int,int,int,int,int,int)
 		0x4A35D0	public: virtual void eqEventQ::Keyboard(void *,int,int,int,int)
 		0x4A3630	private: void eqEventQ::Queue(union eqEvent &)
 		0x4A3670	public: int eqEventQ::Pop(union eqEvent *)
 		0x4A36E0	public: virtual void * eqEventQ::`vector deleting destructor'(unsigned int)
 		0x4A3710	class gfxBitmap * nodeGetBitmap(char const *,bool,bool)
 		0x4A3750	float logf_fast(float)
 		0x4A37D0	public: void Random::Seed(int)
 		0x4A3880	public: float Random::Number(void)
 		0x4A38E0	public: float Random::Normal(float,float)
 		0x4A3930	public: static struct gfxMaterial * modShader::AddStaticMaterial(struct gfxMaterial const &)
 		0x4A3B20	public: static void modShader::KillAll(void)
 		0x4A3B30	public: void modShader::Load(class Stream *,bool)
 		0x4A3F60	public: static class modShader * * modShader::LoadShaderSet(class Stream *,int *,int *,bool)
 		0x4A40C0	public: void modShader::PreLoad(void)
 		0x4A41B0	public: static void modShader::BeginEnvMap(class gfxTexture *,class Matrix34 const &)
 		0x4A4420	public: static void modShader::EndEnvMap(void)
 		0x4A4550	public: void modStatic::Draw(class modShader *)const 
 		0x4A46D0	public: modPackage::modPackage(void)
 		0x4A46F0	public: modPackage::~modPackage(void)
 		0x4A4700	public: bool modPackage::Open(char const *,char const *)
 		0x4A4790	public: void modPackage::Close(void)
 		0x4A47B0	public: class Stream * modPackage::OpenFile(char const *)
 		0x4A4800	public: void modPackage::CloseFile(void)
 		0x4A4820	private: void modPackage::NextItem(void)
 		0x4A48D0	public: void modPackage::SkipTo(char const *)
 		0x4A4970	public: void modPackage::Skip(void)
 		0x4A49A0	public: void modStatic::Optimize(class modShader *)
 		0x4A4A20	public: void modStatic::DrawNoAlpha(class modShader *)const 
 		0x4A4A50	public: void modStatic::DrawEnvMapped(class modShader *,class gfxTexture *,float)const 
 		0x4A4B30	public: void modStatic::DrawOrthoMapped(class modShader *,class gfxTexture *,float,unsigned int)const 
 		0x4A4C50	public: void modStatic::DrawWithTexGenAndTexMatrix(void)const 
 		0x4A4CA0	public: class modStatic * modStatic::Clone(void)const 
 		0x4A4D60	public: void modStatic::CopyFrom(class modStatic const *)
 		0x4A4DB0	public: int modStatic::GetAdjunctCount(void)const 
 		0x4A4DE0	public: int modStatic::GetTriCount(void)const 
 		0x4A4E30	class modStatic * modGetStatic(char const *,void (__cdecl*)(class Vector3 &,void *),void *,bool)
 		0x4A5280	bool GetPivot(class Matrix34 &,char const *,char const *)
 		0x4A52E0	class modStatic * modGetStatic(char const *,float &,bool)
 		0x4A5350	j_nullsub_237
 		0x4A5360	nullsub_237
 		0x4A5370	void vgl_VERTEX_VCT1(float,float,float)
 		0x4A5400	void vgl_VERTEX_VNT1(float,float,float)
 		0x4A5490	void vglSetFormat(unsigned int,unsigned int,unsigned int,unsigned int)
 		0x4A54E0	j_nullsub_238
 		0x4A54F0	nullsub_238
 		0x4A5500	void vglBegin(enum gfxDrawMode,int)
 		0x4A5A90	void vglEnd(void)
 		0x4A5B10	void vglBeginBatch(void)
 		0x4A5B80	void vglEndBatch(void)
 		0x4A5BA0	void vglBindTexture(class gfxTexture *)
 		0x4A5C50	void vglDrawLabel(class Vector3 const &,char const *)
 		0x4A5D00	void vglDrawLabelf(class Vector3 const &,char const *,...)
 		0x4A5D30	void vglSetCloudMap(char const *)
 		0x4A5DE0	void vglSetOffset(float,float,float)
 		0x4A5F00	bool rglEnableDisable(enum rglToken,bool)
 		0x4A6000	bool rglIsEnabled(enum rglToken)
 		0x4A6060	void rglWorldMatrix(class Matrix34 const &)
 		0x4A6110	void rglWorldIdentity(void)
 		0x4A6140	void rglCard(class Vector3 const &)
 		0x4A6160	void rglBindTexture2(class gfxTexture const *)
 		0x4A6190	void tglDrawParticle(class Vector3 const &,float,class Vector4 const &)
 		0x4A6550	void tglDrawRotatedParticle(class Vector3 const &,float,float,class Vector4 const &)
 		0x4A6970	void rglOpenPipe(int,int,bool)
 		0x4A6A00	void rglClosePipe(void)
 		0x4A6A10	void rglBeginFrame(unsigned int)
 		0x4A6A40	void rglEndFrame(void)
 		0x4A6A50	void rglCameraMatrix(class Matrix34 const &)
 		0x4A6A70	int rglAlive(void)
 		0x4A6AB0	void rglDrawBox(class Vector3 const &,class Matrix34 const &)
 		0x4A6D30	void rglDrawSolidBox(class Vector3 const &,class Matrix34 const &,class Vector3 const &)
 		0x4A7050	void rglDrawAxis(float,class Matrix34 const &)
 		0x4A70F0	void rglDrawSphere(float,int)
 		0x4A7200	void rglDrawSphere(float,class Matrix34 const &,int)
 		0x4A7230	void rglDrawEllipsoid(class Vector3 const &,class Matrix34 const &,int)
 		0x4A7310	void rglDrawParticle(class Vector3 const &,float,class Vector4 const &)
 		0x4A7540	void rglResetDrawTexture(void)
 		0x4A7560	void rglDrawTexture(class gfxTexture *)
 		0x4A7730	j_nullsub_330
 		0x4A7740	nullsub_330
 		0x4A7750	void rglPushMatrix(void)
 		0x4A7790	void rglPopMatrix(void)
 		0x4A77D0	void rglMultMatrix(class Matrix34 &)
 		0x4A7880	unsigned int mkfrgba(float,float,float,float)
 		0x4A78E0	public: datParser::datParser(char const *)
 		0x4A7920	public: datParser::~datParser(void)
 		0x4A7940	public: datParserRecord::~datParserRecord(void)
 		0x4A7980	public: class datParser * datParser::AddParser(char const *,class datCallback *)
 		0x4A79D0	private: class datParserRecord & datParser::AddRecord(int,char const *,void *,unsigned short,class datCallback *)
 		0x4A7A90	public: bool datParser::Load(class Stream *,char const *)
 		0x4A7AF0	public: bool datParser::Load(char const *,char const *)
 		0x4A7B40	public: bool datParser::Load(char const *,char const *,char const *)
 		0x4A7B90	public: bool datParser::Save(class Stream *,char const *,bool)
 		0x4A7C00	public: bool datParser::Save(char const *,char const *,bool)
 		0x4A7C50	public: bool datParser::Save(char const *,char const *,char const *,bool)
 		0x4A7CA0	private: void datParser::Read(class datBaseTokenizer &)
 		0x4A7F70	private: void datParser::Write(class datBaseTokenizer &)
 		0x4A81D0	private: void datParser::Indent(class datBaseTokenizer &)
 		0x4A8200	int ParseCSVLine(char const *,int,int,...)
 		0x4A8270	public: void parCsvFile::Kill(void)
 		0x4A82F0	public: bool parCsvFile::Load(char const *,char const *,bool,int)
 		0x4A8600	public: void parCsvFile::Print(void)const 
 		0x4A86A0	public: int parCsvFile::GetInt(int,int)const 
 		0x4A86D0	public: float parCsvFile::GetFloat(int,int)const 
 		0x4A8700	public: int parCsvFile::GetColumn(char const *)const 
 		0x4A8760	public: int parCsvFile::GetRow(int,char const *)const 
 		0x4A87D0	public: int parCsvFile::GetRowSafe(int,char const *)const 
 		0x4A8830	public: void parCsvFile::SetString(int,int,char const *)
 		0x4A8870	public: void parCsvFile::SetInt(int,int,int)
 		0x4A88B0	public: void parCsvFile::SetFloat(int,int,float)
 		0x4A88F0	private: static long __stdcall gfxPipeline::gfxWindowProc(struct HWND__ *,unsigned int,unsigned int,long)
 		0x4A8A80	gfxPipeline_SetLostCallback
 		0x4A8A90	private: static void gfxPipeline::gfxWindowCreate(char const *)
 		0x4A8CA0	public: static void gfxPipeline::SetWindow(bool,int,int)
 		0x4A8CE0	public: static void gfxPipeline::SetRes(int,int,int,int,bool)
 		0x4A90B0	public: static class gfxViewport * gfxPipeline::CreateViewport(void)
 		0x4A9110	public: static void gfxPipeline::Manage(void)
 		0x4A9180	public: static void gfxPipeline::SetTitle(char const *)
 		0x4A91A0	private: static long __stdcall gfxPipeline::gfxEnumZ(struct _DDPIXELFORMAT *,void *)
 		0x4A91F0	private: static long __stdcall gfxPipeline::gfxEnumTexs(struct _DDPIXELFORMAT *,void *)
 		0x4A9270	int __stdcall MultiMonCallback(struct _GUID *,char *,char *,void *,struct HMONITOR__ *)
 		0x4A92B0	public: static void gfxPipeline::SafeBeginGfx(void)
 		0x4A9350	public: static bool gfxPipeline::BeginGfx(void)
 		0x4A9370	public: static bool gfxPipeline::BeginGfx2D(void)
 		0x4A95A0	int __stdcall DDEnumProc(struct _GUID *,char *,char *,void *)
 		0x4A9640	public: static void gfxPipeline::EnumDDAdapters(int,int (__stdcall*)(struct _GUID *,char *,char *,void *),void *)
 		0x4A96C0	public: static bool gfxPipeline::BeginGfx3D(void)
 		0x4AA130	public: static void gfxPipeline::BeginFrame(void)
 		0x4AA270	public: static void gfxPipeline::BeginScene(void)
 		0x4AA2B0	public: static void gfxPipeline::EndScene(void)
 		0x4AA330	public: static void gfxPipeline::EndFrame(void)
 		0x4AA590	public: static void gfxPipeline::BeginOffscreen(void)
 		0x4AA5A0	public: static void gfxPipeline::EndOffscreen(void)
 		0x4AA5B0	public: static void gfxPipeline::FlushFrame(void)
 		0x4AA5C0	public: static void gfxPipeline::RefreshFrame(void)
 		0x4AA750	public: static void gfxPipeline::EndGfx(void)
 		0x4AA760	public: static void gfxPipeline::EndGfx3D(void)
 		0x4AA9E0	long __stdcall EnumAllSurfCallback(struct IDirectDrawSurface7 *,struct DDSURFACEDESC2 *,void *)
 		0x4AAA10	public: static void gfxPipeline::EndGfx2D(void)
 		0x4AAAF0	public: static void gfxPipeline::Draw(enum gfxDrawMode,unsigned int,int,struct gfxStridedData const &)
 		0x4AAB50	public: static void gfxPipeline::Draw(enum gfxDrawMode,unsigned int,int,void *)
 		0x4AABB0	public: static void gfxPipeline::DrawIdx(enum gfxDrawMode,unsigned int,int,struct gfxStridedData const &,unsigned int,unsigned short *)
 		0x4AAC20	public: static void gfxPipeline::DrawIdx(enum gfxDrawMode,unsigned int,int,void *,unsigned int,unsigned short *)
 		0x4AAC90	public: static class gfxImage * gfxPipeline::CreateReadbackImage(void)
 		0x4AACC0	public: static void gfxPipeline::Readback(class gfxImage *,int,int,int,int)
 		0x4AADC0	public: static void gfxPipeline::Clear(int,unsigned int,float,unsigned int)
 		0x4AAEC0	public: static void gfxPipeline::Blit2D(class Vector4 const &,unsigned short *,unsigned char *,int,unsigned int)
 		0x4AB1C0	public: static void gfxPipeline::BlitText(class Vector4 const &,unsigned short *,unsigned char *,int,unsigned int)
 		0x4AB4C0	public: static void gfxPipeline::CopyBitmap(int,int,class gfxBitmap *,int,int,int,int,bool)
 		0x4AB520	public: static void gfxPipeline::ClearRect(int,int,int,int,unsigned int)
 		0x4AB570	public: static bool gfxPipeline::SetRenderTarget(class gfxTexture const *)
 		0x4AB660	public: gfxVertexBuffer::gfxVertexBuffer(struct IDirect3DVertexBuffer7 *)
 		0x4AB690	public: gfxVertexBuffer::gfxVertexBuffer(unsigned int,unsigned int)
 		0x4AB6E0	public: gfxVertexBuffer::~gfxVertexBuffer(void)
 		0x4AB730	public: static void gfxVertexBuffer::RestoreAll(void)
 		0x4AB800	public: static void gfxVertexBuffer::KillAll(void)
 		0x4AB830	public: static struct gfxVertexBuffer * gfxPipeline::CreateVertexBuffer(unsigned int,unsigned int,bool)
 		0x4AB950	public: static void gfxPipeline::DestroyVertexBuffer(struct gfxVertexBuffer *)
 		0x4AB970	public: static void * gfxPipeline::DoLockVertexBuffer(struct gfxVertexBuffer *,unsigned int)
 		0x4AB9C0	private: static void gfxPipeline::DoUnlockVertexBuffer(struct gfxVertexBuffer *)
 		0x4ABA00	private: static void gfxPipeline::OptimizeVertexBuffer(struct gfxVertexBuffer *)
 		0x4ABA50	public: static void gfxPipeline::DrawVB(enum gfxDrawMode,unsigned int,unsigned int,struct gfxVertexBuffer *)
 		0x4ABB40	public: static void gfxPipeline::DrawIdxVB(enum gfxDrawMode,unsigned int,unsigned int,struct gfxVertexBuffer *,unsigned int,unsigned short *)
 		0x4ABC50	public: static void gfxPipeline::PersistVertexBuffer(struct gfxVertexBuffer *)
 		0x4ABD00	bool gfxSaveSettings(void)
 		0x4ABD70	bool gfxLoadSettings(void)
 		0x4ABE00	bool gfxAutoDetect(bool *)
 		0x4AC030	AutoDetectCallback
 		0x4AC3D0	DeviceCallback
 		0x4AC540	gfxLoadVideoDatabse
 		0x4AC6F0	ResCallback
 		0x4AC820	void gfxSafeMode(void)
 		0x4AC870	void gfxApplySettings(void)
 		0x4AC8B0	void gfxDebugf(int,char const *,...)
 		0x4AC8C0	int ilog2(int)
 		0x4AC8E0	private: gfxTexture::gfxTexture(void)
 		0x4AC910	private: gfxTexture::~gfxTexture(void)
 		0x4AC9B0	public: static void gfxTexture::KillAll(void)
 		0x4AC9F0	public: static void gfxTexture::SetLODs(void)
 		0x4ACA10	private: void gfxTexture::MarkFirstUse(void)
 		0x4ACA30	private: void gfxTexture::MarkHigherUse(void)
 		0x4ACA90	public: static class gfxTexture * gfxTexture::Create(int,int,enum gfxImage::gfxImageFormat,enum gfxImage::gfxImageFormat,int)
 		0x4AD090	public: static class gfxTexture * gfxTexture::Create(class gfxImage *,bool)
 		0x4AD100	public: void gfxTexture::Load(class gfxImage *)
 		0x4AD720	public: class gfxTexture * gfxTexture::CreateFromTexture(char const *,int,int,int,int)
 		0x4AD730	public: static void gfxTexture::SetDefaultMIPMapEnv(unsigned int,float)
 		0x4AD740	public: static void gfxTexture::GetDefaultMIPMapEnv(unsigned int &,float &)
 		0x4AD750	public: void gfxTexture::SetMIPMapEnv(unsigned int,float)
 		0x4AD760	public: void gfxTexture::GetMIPMapEnv(unsigned int &,float &)
 		0x4AD770	public: static void gfxTexture::CalcMIPMapEnv(int,int,unsigned short &,unsigned short &)
 		0x4AD780	public: static void gfxTexture::EnableTrilinearMipMaping(bool)
 		0x4AD790	public: void gfxTexture::PreLoad(void)
 		0x4AD7E0	public: void gfxTexture::MakeResident(void)
 		0x4AD820	public: void gfxTexture::MakeUnresident(void)
 		0x4AD830	public: static void gfxTexture::MakeAllUnresident(void)
 		0x4AD850	public: static void gfxTexture::EnableCache(bool)
 		0x4AD880	public: static void gfxTexture::InitCache(void)
 		0x4ADAD0	private: gfxTextureCacheEntry::gfxTextureCacheEntry(struct IDirectDrawSurface7 *,class gfxTextureCacheEntry *)
 		0x4ADB00	public: void gfxTextureCacheEntry::Evict(void)
 		0x4ADB30	public: void gfxTextureCacheEntry::Lease(class gfxTexture *)
 		0x4ADB70	public: gfxTextureCacheEntry::~gfxTextureCacheEntry(void)
 		0x4ADB90	public: gfxTextureCachePool::gfxTextureCachePool(class gfxTextureCachePool *)
 		0x4ADBB0	public: gfxTextureCachePool::~gfxTextureCachePool(void)
 		0x4ADBE0	public: bool gfxTextureCachePool::IsCompatibleWith(class gfxTexture *)
 		0x4ADC90	public: void gfxTextureCachePool::Init(class gfxTexture *)
 		0x4ADCF0	public: void gfxTextureCachePool::FindEntry(class gfxTexture *)
 		0x4ADD30	public: bool gfxTextureCachePool::AddSlot(void)
 		0x4ADE30	public: static void gfxTexture::ShutdownCache(void)
 		0x4ADED0	public: struct IDirectDrawSurface7 * gfxTexture::FindEntry(void)
 		0x4ADF00	public: static class gfxTexture * gfxTexture::CreateRenderTarget(int,int,unsigned int,unsigned int)
 		0x4ADFD0	public: static class gfxTexture * gfxTexture::CreateCubeMap(int,int,class gfxTexture * * const)
 		0x4AE1A0	public: void gfxTexture::SetTexEnv(unsigned int)
 		0x4AE1B0	public: void gfxTexture::SetName(char const *)
 		0x4AE1E0	public: void gfxTexture::Blit(int,int,class gfxTexture *,int,int,int,int)
 		0x4AE250	public: class gfxTexture * gfxTexture::Clone(void)
 		0x4AE370	private: gfxBitmap::gfxBitmap(int,int)
 		0x4AE3B0	public: void gfxBitmap::SetName(char const *)
 		0x4AE3E0	private: gfxBitmap::~gfxBitmap(void)
 		0x4AE440	public: static void gfxBitmap::KillAll(void)
 		0x4AE480	public: static class gfxBitmap * gfxBitmap::Create(class gfxImage *,bool)
 		0x4AE4D0	public: static class gfxBitmap * gfxBitmap::Create(int,int,bool)
 		0x4AE580	public: void gfxBitmap::Clear(unsigned int)
 		0x4AE5C0	public: bool gfxBitmap::Load(class gfxImage *)
 		0x4AE8C0	private: gfxImage::~gfxImage(void)
 		0x4AE920	public: static class gfxImage * gfxImage::Create(int,int,enum gfxImage::gfxImageFormat,enum gfxImage::gfxImageFormat,int)
 		0x4AEA30	public: static class gfxImage * gfxImage::GetFont(int &,int &)
 		0x4AEBA0	public: void gfxImage::Halve(void)
 		0x4AEC90	public: void gfxImage::GenerateMipmaps(void)
 		0x4AEDC0	public: void gfxImage::Scale(int,int)
 		0x4AF1A0	public: void gfxImage::Reformat(enum gfxImage::gfxImageFormat,enum gfxImage::gfxImageFormat)
 		0x4AF2D0	public: unsigned int gfxImage::GetDominantColor(void)const 
 		0x4AF470	public: void gfxImage::Flip(void)
 		0x4AF4E0	bool gfxSaveTargaImage(char const *,class gfxImage *)
 		0x4AF8F0	class Stream * gfxOpenRawBmpStream(char const *,int,int)
 		0x4AFA60	void gfxWriteRawBmpStream(class Stream *,void *,int)
 		0x4AFA90	void gfxCloseRawBmpStream(class Stream *)
 		0x4AFAB0	bool gfxSaveBmpImage(char const *,class gfxImage *)
 		0x4AFDE0	class gfxImage * gfxLoadTargaImage(char const *,bool)
 		0x4AFFC0	class gfxImage * gfxLoadTexImage(char const *,bool)
 		0x4B0075	LoadTEX_P8
 		0x4B0259	LoadTEX_PA8
 		0x4B043F	LoadTEX_P8A8
 		0x4B052D	LoadTEX_P4
 		0x4B0770	LoadTEX_PA4
 		0x4B09C6	LoadTEX_RGB888
 		0x4B0A2E	LoadTEX_RGBA8888
 		0x4B0A8F	LoadTEX_ARGB1555
 		0x4B0AF0	LoadTEX_Invalid
 		0x4B0BB0	texImage_CheckRes
 		0x4B0BD0	class gfxImage * gfxLoadRawImage(char const *,bool)
 		0x4B0D50	class gfxImage * gfxLoadBmpImage(char const *,bool)
 		0x4B1040	class gfxImage * gfxLoadImageAll(char const *,bool)
 		0x4B1090	void gfxDrawFont(class Vector4 const &,char const *,struct gfxFontInfo const &)
 		0x4B11C0	void gfxDrawFont(int,int,char const *,struct gfxFontInfo const &)
 		0x4B1200	void gfxCreateFont(void)
 		0x4B1260	int gfxFontGetWidth(void)
 		0x4B1270	int gfxFontGetHeight(void)
 		0x4B1280	void gfxDrawFont(int,int,char const *)
 		0x4B12D0	void gfxReleaseFont(void)
 		0x4B1330	void gfxComputeFontExtents(int &,int &,char const *,struct gfxFontInfo const &)
 		0x4B13A0	private: gfxViewport::gfxViewport(void)
 		0x4B14A0	public: void gfxViewport::ResetWindow(void)
 		0x4B14C0	public: void gfxViewport::SetWindow(int,int,int,int,float,float)
 		0x4B1640	public: void gfxViewport::Perspective(float,float,float,float)
 		0x4B1800	public: void gfxViewport::Ortho(float,float,float,float,float,float)
 		0x4B18D0	private: void gfxViewport::DoFlush(void)
 		0x4B1960	public: void gfxViewport::Project(class Vector4 &,class Vector4 &)
 		0x4B19B0	public: float gfxViewport::ComputeVFOV(float)const 
 		0x4B19D0	public: enum gfxCullStatus gfxViewport::IsSphereVisible(float,float,float,float,float *)const 
 		0x4B1BB0	public: void gfxMaterial::Reset(void)
 		0x4B1C00	public: void gfxLight::Reset(void)
 		0x4B1C70	private: void gfxRenderState::Init(void)
 		0x4B1DA0	public: void gfxRenderState::Default(void)
 		0x4B2150	public: unsigned int gfxRenderState::LerpRGBA(unsigned int,unsigned int,float)
 		0x4B2220	public: void gfxRenderState::LightEnable(int,bool)
 		0x4B2270	public: void gfxRenderState::SetLight(int,struct gfxLight const *)
 		0x4B22D0	public: void gfxRenderState::DisableAllLights(void)
 		0x4B2300	public: void gfxRenderState::GetLight(int,struct gfxLight *)
 		0x4B2330	public: void gfxRenderState::SetTexSource(int,int)
 		0x4B2350	public: void gfxRenderState::SetBlendSet(enum gfxBlendSet,unsigned char)
 		0x4B25F0	public: void gfxRenderState::SetTexTransform(int,int,bool)
 		0x4B2620	public: void gfxRenderState::SetTexMipmapBias(int,float)
 		0x4B2640	public: void gfxRenderState::SetTexMatrix(int,class Matrix44 const &)
 		0x4B2660	public: void gfxRenderState::SetBlendMatrix(int,class Matrix44 const &)
 		0x4B2680	public: static void gfxRenderState::SetCard(class Vector3 const &)
 		0x4B2750	public: static void gfxRenderState::SetCard(class Vector4 const &)
 		0x4B2820	private: static void gfxRenderState::Regenerate(void)
 		0x4B2930	j_nullsub_240
 		0x4B2940	nullsub_240
 		0x4B2950	j_nullsub_241
 		0x4B2960	nullsub_241
 		0x4B2970	public: static void gfxRenderState::SetCamera(class Matrix34 const &)
 		0x4B2A20	public: static void gfxRenderState::SetCamera(class Matrix44 const &)
 		0x4B2A80	public: static void gfxRenderState::SetCameraFull(class Matrix34 const &)
 		0x4B2B50	public: static void gfxViewport::DoPerspective(class gfxViewport *)
 		0x4B2CE0	public: static void gfxPipeline::StartFade(unsigned int,float)
 		0x4B2D20	public: static void gfxPipeline::SetFade(unsigned int)
 		0x4B2D40	public: static bool gfxPipeline::CopyClippedBitmap(int,int,class gfxBitmap *,int,int,int,int,bool)
 		0x4B2D80	public: static bool gfxPipeline::CopyClippedBitmap(int,int,class gfxBitmap *,int,int,int,int,int,int,int,int,bool)
 		0x4B2E30	unsigned int gfxFVFSize(unsigned int)
 		0x4B2E80	unsigned int gfxFVFOffset(unsigned int,unsigned int)
 		0x4B2EE0	private: static void gfxPipeline::ForceSetViewport(class gfxViewport *)
 		0x4B3020	int gfxSetTexReduceSize(int)
 		0x4B3040	class gfxImage * gfxDefaultPrepareImage(class gfxImage *,char const *,bool)
 		0x4B30A0	void gfxAnnotateImage(class gfxImage *,char const *)
 		0x4B30F0	class gfxTexture * gfxGetTexture(char const *,bool)
 		0x4B31D0	void gfxFreeTexture(class gfxTexture *)
 		0x4B3210	class gfxBitmap * gfxGetBitmap(char const *,bool,bool)
 		0x4B32D0	void gfxFreeBitmap(class gfxBitmap *)
 		0x4B3310	public: static void gfxPacket::ForceCPV(unsigned int)
 		0x4B3320	public: static void gfxPacket::BeginRef(void)
 		0x4B3330	public: static void gfxPacket::BeginProp(void)
 		0x4B3340	public: void gfxPacket::Draw(unsigned int)const 
 		0x4B34A0	j_nullsub_242
 		0x4B34B0	nullsub_242
 		0x4B34C0	j_nullsub_243
 		0x4B34D0	nullsub_243
 		0x4B34E0	public: void gfxPacket::Draw(class Matrix44 const *,unsigned int)const 
 		0x4B38A0	public: gfxPacket::gfxPacket(unsigned int,unsigned int,unsigned int,unsigned char const *,unsigned int,unsigned short const *,unsigned int,class gfxReskin *,unsigned int,unsigned char,unsigned char const *,unsigned char const *,bool)
 		0x4B3BE0	public: void gfxPacket::GetSkinnedVert(class Matrix34 const *,class Vector3 &,int)const 
 		0x4B3C10	public: void gfxPacket::GetPosition(class Vector3 &,int)const 
 		0x4B3C70	public: void gfxPacket::SetPosition(class Vector3 const &,int)const 
 		0x4B3CF0	public: void gfxPacket::GetNormal(class Vector3 &,int)const 
 		0x4B3D90	public: void gfxPacket::SetNormal(class Vector3 const &,int)const 
 		0x4B3E20	public: void gfxPacket::GetTexCoord(class Vector2 &,int)const 
 		0x4B3EC0	public: void gfxPacket::GetTri(int * const,int)const 
 		0x4B3F00	public: static void gfxPacket::SetPacking(float,unsigned char,unsigned char,unsigned char,float,unsigned char)
 		0x4B3F40	public: static void gfxPacket::SetDefaultPacking(void)
 		0x4B3F60	public: static void gfxPacket::AutoSetPacking(unsigned int,unsigned int,unsigned char const *)
 		0x4B40F0	public: class gfxPacket * gfxPacket::Clone(void)const 
 		0x4B4170	public: gfxPacket::gfxPacket(class gfxPacket const *)
 		0x4B4260	public: void gfxPacket::CopyFrom(class gfxPacket const *)
 		0x4B43E0	protected: void gfxPacket::AllocateVertexBuffer(void)
 		0x4B4570	public: static void gfxPacket::ReserveVertexBuffer(unsigned int,unsigned int)
 		0x4B45D0	protected: static unsigned char * gfxPacket::Persist(struct IDirect3DVertexBuffer7 *,unsigned int,void *,unsigned int)
 		0x4B4640	public: static void gfxPacket::FreeAllVertexBuffers(void)
 		0x4B4690	public: static void gfxPacket::RestoreAllVertexBuffers(void)
 		0x4B4720	protected: void gfxPacket::DoLock(void)
 		0x4B4740	protected: void gfxPacket::DoUnlock(void)
 		0x4B4760	public: void gfxPacket::OrthoMap(float)
 		0x4B4860	public: static class gfxPacketList * gfxPacket::MakeList(class gfxPacket *)
 		0x4B4870	public: static void gfxPacket::DrawList(class gfxPacketList const *)
 		0x4B48E0	class gfxTextureMovie * gfxGetTextureMovie(class gfxTexture * &,char const *,bool)
 		0x4B4AF0	public: static void gfxTextureMovie::UpdateAll(float)
 		0x4B4B20	public: static void gfxTextureMovie::KillAll(void)
 		0x4B4B30	public: void gfxTextureMovie::Update(float)
 		0x4B4BA0	private: gfxTextureMovie::gfxTextureMovie(char const *,int)
 		0x4B4C00	public: void gfxTextureMovie::AddClient(class gfxTexture * *)
 		0x4B4C40	public: void gfxRenderState::DoFlush(class gfxRenderStateData *)
 		0x4B53A0	public: static void gfxPipeline::BeginInternal(void)
 		0x4B53C0	public: static void gfxPipeline::EndInternal(void)
 		0x4B5420	j_nullsub_244
 		0x4B5430	nullsub_244
 		0x4B5440	public: static void gfxPipeline::Render(enum gfxDrawMode,unsigned int,unsigned int,void *)
 		0x4B54B0	public: static void gfxPipeline::RenderIdx(enum gfxDrawMode,unsigned int,unsigned int,void *,unsigned int,unsigned short *)
 		0x4B7430	nullsub_281
 		0x4B7490	nullsub_21
 		0x4B98B0	public: virtual long __stdcall AgeDevice::GetInfo(unsigned long,void *,unsigned long)
 		0x4B98D0	public: virtual long __stdcall AgeDevice::GetClipPlane(unsigned long,float *)
 		0x4B98F0	public: virtual long __stdcall AgeDevice::SetClipPlane(unsigned long,float *)
 		0x4B9910	public: virtual long __stdcall AgeDevice::GetLightEnable(unsigned long,int *)
 		0x4B9930	public: virtual long __stdcall AgeDevice::LightEnable(unsigned long,int)
 		0x4B9950	public: virtual long __stdcall AgeDevice::Load(struct IDirectDrawSurface7 *,struct tagPOINT *,struct IDirectDrawSurface7 *,struct tagRECT *,unsigned long)
 		0x4B99B0	public: virtual long __stdcall AgeDevice::CreateStateBlock(enum _D3DSTATEBLOCKTYPE,unsigned long *)
 		0x4B99D0	public: virtual long __stdcall AgeDevice::DeleteStateBlock(unsigned long)
 		0x4B99F0	public: virtual long __stdcall AgeDevice::CaptureStateBlock(unsigned long)
 		0x4B9A10	public: virtual long __stdcall AgeDevice::ApplyStateBlock(unsigned long)
 		0x4B9A30	public: virtual long __stdcall AgeDevice::ValidateDevice(unsigned long *)
 		0x4B9A50	public: virtual long __stdcall AgeDevice::SetTextureStageState(unsigned long,enum _D3DTEXTURESTAGESTATETYPE,unsigned long)
 		0x4B9C10	nullsub_22
 		0x4B9C90	public: virtual long __stdcall AgeDevice::GetTextureStageState(unsigned long,enum _D3DTEXTURESTAGESTATETYPE,unsigned long *)
 		0x4B9CB0	public: virtual long __stdcall AgeDevice::SetTexture(unsigned long,struct IDirectDrawSurface7 *)
 		0x4B9D50	public: virtual long __stdcall AgeDevice::GetTexture(unsigned long,struct IDirectDrawSurface7 * *)
 		0x4B9D70	public: virtual long __stdcall AgeDevice::ComputeSphereVisibility(struct _D3DVECTOR *,float *,unsigned long,unsigned long,unsigned long *)
 		0x4B9D90	public: virtual long __stdcall AgeDevice::DrawIndexedPrimitiveVB(enum _D3DPRIMITIVETYPE,struct IDirect3DVertexBuffer7 *,unsigned long,unsigned long,unsigned short *,unsigned long,unsigned long)
 		0x4B9DB0	public: virtual long __stdcall AgeDevice::DrawPrimitiveVB(enum _D3DPRIMITIVETYPE,struct IDirect3DVertexBuffer7 *,unsigned long,unsigned long,unsigned long)
 		0x4B9DD0	public: virtual long __stdcall AgeDevice::DrawIndexedPrimitiveStrided(enum _D3DPRIMITIVETYPE,unsigned long,struct _D3DDRAWPRIMITIVESTRIDEDDATA *,unsigned long,unsigned short *,unsigned long,unsigned long)
 		0x4B9DF0	public: virtual long __stdcall AgeDevice::DrawPrimitiveStrided(enum _D3DPRIMITIVETYPE,unsigned long,struct _D3DDRAWPRIMITIVESTRIDEDDATA *,unsigned long,unsigned long)
 		0x4B9E10	public: virtual long __stdcall AgeDevice::GetClipStatus(struct _D3DCLIPSTATUS *)
 		0x4B9E30	public: virtual long __stdcall AgeDevice::SetClipStatus(struct _D3DCLIPSTATUS *)
 		0x4B9E50	public: virtual long __stdcall AgeDevice::DrawIndexedPrimitive(enum _D3DPRIMITIVETYPE,unsigned long,void *,unsigned long,unsigned short *,unsigned long,unsigned long)
 		0x4B9FF0	public: virtual long __stdcall AgeDevice::DrawPrimitive(enum _D3DPRIMITIVETYPE,unsigned long,void *,unsigned long,unsigned long)
 		0x4BA0F0	public: virtual long __stdcall AgeDevice::PreLoad(struct IDirectDrawSurface7 *)
 		0x4BA110	public: virtual long __stdcall AgeDevice::EndStateBlock(unsigned long *)
 		0x4BA130	public: virtual long __stdcall AgeDevice::BeginStateBlock(void)
 		0x4BA150	public: virtual long __stdcall AgeDevice::GetRenderState(enum _D3DRENDERSTATETYPE,unsigned long *)
 		0x4BA170	public: virtual long __stdcall AgeDevice::SetRenderState(enum _D3DRENDERSTATETYPE,unsigned long)
 		0x4BA190	public: virtual long __stdcall AgeDevice::GetLight(unsigned long,struct _D3DLIGHT7 *)
 		0x4BA1C0	public: virtual long __stdcall AgeDevice::SetLight(unsigned long,struct _D3DLIGHT7 *)
 		0x4BA1F0	public: virtual long __stdcall AgeDevice::GetMaterial(struct _D3DMATERIAL7 *)
 		0x4BA210	public: virtual long __stdcall AgeDevice::SetMaterial(struct _D3DMATERIAL7 *)
 		0x4BA230	public: virtual long __stdcall AgeDevice::GetViewport(struct _D3DVIEWPORT7 *)
 		0x4BA250	public: virtual long __stdcall AgeDevice::MultiplyTransform(enum _D3DTRANSFORMSTATETYPE,struct _D3DMATRIX *)
 		0x4BA270	public: virtual long __stdcall AgeDevice::SetViewport(struct _D3DVIEWPORT7 *)
 		0x4BA280	public: virtual long __stdcall AgeDevice::GetTransform(enum _D3DTRANSFORMSTATETYPE,struct _D3DMATRIX *)
 		0x4BA2A0	public: virtual long __stdcall AgeDevice::SetTransform(enum _D3DTRANSFORMSTATETYPE,struct _D3DMATRIX *)
 		0x4BA2B0	public: virtual long __stdcall AgeDevice::Clear(unsigned long,struct _D3DRECT *,unsigned long,unsigned long,float,unsigned long)
 		0x4BA370	public: virtual long __stdcall AgeDevice::GetRenderTarget(struct IDirectDrawSurface7 * *)
 		0x4BA390	public: virtual long __stdcall AgeDevice::SetRenderTarget(struct IDirectDrawSurface7 *,unsigned long)
 		0x4BA550	public: virtual long __stdcall AgeDevice::GetDirect3D(struct IDirect3D7 * *)
 		0x4BA570	public: virtual long __stdcall AgeDevice::EndScene(void)
 		0x4BA590	public: virtual long __stdcall AgeDevice::BeginScene(void)
 		0x4BA600	public: virtual long __stdcall AgeDevice::EnumTextureFormats(long (__stdcall*)(struct _DDPIXELFORMAT *,void *),void *)
 		0x4BA630	public: virtual long __stdcall AgeDevice::GetCaps(struct _D3DDeviceDesc7 *)
 		0x4BA690	public: virtual unsigned long __stdcall AgeDevice::Release(void)
 		0x4BA6C0	public: virtual unsigned long __stdcall AgeDevice::AddRef(void)
 		0x4BA6D0	public: virtual long __stdcall AgeDevice::QueryInterface(struct _GUID const &,void * *)
 		0x4BA6F0	public: virtual long __stdcall AgeDevice::Initialize(struct IDirectDrawSurface7 *)
 		0x4BA890	_CreateAgeDevice
 		0x4BA8B0	public: static void ioInput::Begin(bool)
 		0x4BA8E0	public: static void ioInput::End(void)
 		0x4BA900	public: static void ioInput::Poll(void)
 		0x4BA910	public: static void ioInput::Update(void)
 		0x4BA930	public: static bool ioEventQueue::Pop(struct ioEvent &)
 		0x4BA980	public: static bool ioEventQueue::Peek(struct ioEvent &,int &)
 		0x4BA9D0	public: static void ioEventQueue::Queue(enum ioEvent::ioEventType,int,int,int)
 		0x4BAA50	public: static void ioEventQueue::Command(void *)
 		0x4BAA70	public: static void ioKeyboard::Begin(bool)
 		0x4BAB60	public: static void ioKeyboard::End(void)
 		0x4BABA0	public: static void ioKeyboard::Update(void)
 		0x4BAC20	public: static int ioKeyboard::GetBufferedInput(char *,int)
 		0x4BACD0	public: winDispatchable::winDispatchable(unsigned int)
 		0x4BAD00	public: virtual winDispatchable::~winDispatchable(void)
 		0x4BAD20	long __stdcall InputWindowProc(struct HWND__ *,unsigned int,unsigned int,long)
 		0x4BAF0F	glb_4BAF0F
 		0x4BAF68	glb_4BAF68
 		0x4BAFBD	glb_4BAFBD
 		0x4BB003	glb_4BB003
 		0x4BB05A	glb_4BB05A
 		0x4BB130	KeyCodeToEventCode
 		0x4BB160	SetWindowFocus
 		0x4BB180	ReleaseWindowFocus
 		0x4BB1A0	void diInit(void)
 		0x4BB1F0	public: virtual void * winDispatchable::`scalar deleting destructor'(unsigned int)
 		0x4BB220	public: static void ioMouse::Begin(bool)
 		0x4BB360	public: static void ioMouse::End(void)
 		0x4BB3A0	public: static void ioMouse::Update(void)
 		0x4BB4E0	private: void ioPad::Begin(int)
 		0x4BB520	private: void ioPad::End(void)
 		0x4BB530	private: void ioPad::Update(void)
 		0x4BB710	float AddDeadZone(float,float)
 		0x4BB760	public: static void ioPad::BeginAll(void)
 		0x4BB780	public: static void ioPad::EndAll(void)
 		0x4BB7A0	public: static void ioPad::UpdateAll(void)
 		0x4BB7C0	public: ioPad::ioPad(void)
 		0x4BB7E0	public: ioPad::~ioPad(void)
 		0x4BB7F0	private: static int __stdcall ioJoystick::EnumDeviceProc(struct DIDEVICEINSTANCEA const *,void *)
 		0x4BBA00	public: static void ioJoystick::BeginAll(void)
 		0x4BBA50	public: static void ioJoystick::PollAll(void)
 		0x4BBA80	public: static void ioJoystick::UpdateAll(void)
 		0x4BBAB0	public: static void ioJoystick::EndAll(void)
 		0x4BBAE0	private: static int __stdcall ioJoystick::EnumObjectProc(struct DIDEVICEOBJECTINSTANCEA const *,void *)
 		0x4BBAF0	private: void ioJoystick::Begin(void)
 		0x4BBC50	private: void ioJoystick::Poll(void)
 		0x4BBC60	private: void ioJoystick::Update(void)
 		0x4BBD20	private: void ioJoystick::End(void)
 		0x4BBD50	void DisableGlobalSeed(void)
 		0x4BBD80	void EnableGlobalSeed(void)
 		0x4BBDB0	void ResetRandomSeed(void)
 		0x4BBDC0	int irand(int)
 		0x4BBDF0	int irand(void)
 		0x4BBE30	float frand(void)
 		0x4BBE50	float frand(int)
 		0x4BBE70	_rand
 		0x4BBF20	public: void Matrix34::Identity(void)
 		0x4BBF50	public: void Matrix34::Identity3x3(void)
 		0x4BBF80	public: void Matrix34::Zero(void)
 		0x4BBFB0	public: void Matrix34::Set(class Matrix34 const &)
 		0x4BC000	public: void Matrix34::Add(class Matrix34 const &)
 		0x4BC080	public: void Matrix34::Add(class Matrix34 const &,class Matrix34 const &)
 		0x4BC100	public: void Matrix34::Add3x3(class Matrix34 const &)
 		0x4BC160	public: void Matrix34::Add3x3(class Matrix34 const &,class Matrix34 const &)
 		0x4BC1C0	public: void Matrix34::Subtract(class Matrix34 const &)
 		0x4BC240	public: void Matrix34::Subtract(class Matrix34 const &,class Matrix34 const &)
 		0x4BC2C0	public: void Matrix34::Subtract3x3(class Matrix34 const &)
 		0x4BC320	public: void Matrix34::Subtract3x3(class Matrix34 const &,class Matrix34 const &)
 		0x4BC380	public: void Matrix34::AddScaled(class Matrix34 const &,float)
 		0x4BC400	public: void Matrix34::Dot(class Matrix34 const &)
 		0x4BC580	public: void Matrix34::Dot(class Matrix34 const &,class Matrix34 const &)
 		0x4BC6C0	public: void Matrix34::DotTranspose(class Matrix34 const &)
 		0x4BC830	public: void Matrix34::DotTranspose(class Matrix34 const &,class Matrix34 const &)
 		0x4BC970	public: void Matrix34::Dot3x3(class Matrix34 const &)
 		0x4BCA90	public: void Matrix34::Dot3x3(class Matrix34 const &,class Matrix34 const &)
 		0x4BCB80	public: void Matrix34::Dot3x3Transpose(class Matrix34 const &)
 		0x4BCC80	public: void Matrix34::Dot3x3Transpose(class Matrix34 const &,class Matrix34 const &)
 		0x4BCD70	public: void Matrix34::Rotate(class Vector3 const &,float)
 		0x4BCDA0	public: void Matrix34::RotateX(float)
 		0x4BCDD0	public: void Matrix34::RotateY(float)
 		0x4BCE00	public: void Matrix34::RotateZ(float)
 		0x4BCE30	public: void Matrix34::RotateUnitAxis(class Vector3 const &,float)
 		0x4BCE60	public: void Matrix34::RotateFull(class Vector3 const &,float)
 		0x4BCEA0	public: void Matrix34::RotateFullX(float)
 		0x4BCEE0	public: void Matrix34::RotateFullY(float)
 		0x4BCF20	public: void Matrix34::RotateFullZ(float)
 		0x4BCF60	public: void Matrix34::RotateFullUnitAxis(class Vector3 const &,float)
 		0x4BCFA0	public: void Matrix34::MakeRotate(class Vector3 const &,float)
 		0x4BD100	public: void Matrix34::MakeRotateX(float)
 		0x4BD140	public: void Matrix34::MakeRotateY(float)
 		0x4BD180	public: void Matrix34::MakeRotateZ(float)
 		0x4BD1C0	public: void Matrix34::MakeRotateUnitAxis(class Vector3 const &,float)
 		0x4BD290	public: void Matrix34::RotateTo(class Vector3 const &,class Vector3 const &)
 		0x4BD380	public: void Matrix34::RotateTo(class Vector3 const &,class Vector3 const &,float)
 		0x4BD480	public: class Vector3 Matrix34::GetEulers(char const *)const 
 		0x4BD6C0	public: class Vector3 Matrix34::GetEulers(void)const 
 		0x4BD710	public: void Matrix34::FromEulers(class Vector3 const &,char *)
 		0x4BD810	public: void Matrix34::FromEulersXYZ(class Vector3 const &)
 		0x4BD920	public: void Matrix34::FromEulersXZY(class Vector3 const &)
 		0x4BDA30	public: void Matrix34::FromEulersYXZ(class Vector3 const &)
 		0x4BDB50	public: void Matrix34::FromEulersYZX(class Vector3 const &)
 		0x4BDC60	public: void Matrix34::FromEulersZXY(class Vector3 const &)
 		0x4BDD70	public: void Matrix34::FromEulersZYX(class Vector3 const &)
 		0x4BDE80	public: void Matrix34::FromQuaternion(class Quaternion const &)
 		0x4BDF40	public: void Matrix34::ToEulers(class Vector3 &,char *)const 
 		0x4BE040	public: void Matrix34::ToEulersXYZ(class Vector3 &)const 
 		0x4BE110	public: void Matrix34::ToEulersXZY(class Vector3 &)const 
 		0x4BE1D0	public: void Matrix34::ToEulersYXZ(class Vector3 &)const 
 		0x4BE2A0	public: void Matrix34::ToEulersYZX(class Vector3 &)const 
 		0x4BE360	public: void Matrix34::ToEulersZXY(class Vector3 &)const 
 		0x4BE430	public: void Matrix34::ToEulersZYX(class Vector3 &)const 
 		0x4BE500	public: void Matrix34::Scale(float)
 		0x4BE560	public: void Matrix34::Scale(float,float,float)
 		0x4BE5C0	public: void Matrix34::ScaleFull(float)
 		0x4BE640	public: void Matrix34::ScaleFull(float,float,float)
 		0x4BE6C0	public: void Matrix34::MakeScale(float)
 		0x4BE6F0	public: void Matrix34::MakeScale(float,float,float)
 		0x4BE720	public: void Matrix34::Inverse(void)
 		0x4BE890	public: void Matrix34::Inverse(class Matrix34 const &)
 		0x4BE8B0	public: void Matrix34::FastInverse(void)
 		0x4BE8E0	public: void Matrix34::FastInverse(class Matrix34 const &)
 		0x4BE990	public: void Matrix34::Transpose(void)
 		0x4BE9C0	public: void Matrix34::Transpose(class Matrix34 const &)
 		0x4BEA00	public: void Matrix34::Transpose3x4(void)
 		0x4BEA80	public: void Matrix34::Transpose3x4(class Matrix34 const &)
 		0x4BEB20	public: void Matrix34::LookAt(class Vector3 const &,class Vector3 const &)
 		0x4BEC50	public: void Matrix34::PolarView(float,float,float,float)
 		0x4BECA0	public: void Matrix34::GetPolar(class Vector4 *,class Vector3 *,float)const 
 		0x4BECE0	public: void Matrix34::GetLookAt(class Vector3 *,class Vector3 *,float)const 
 		0x4BED30	public: void Matrix34::Dot3x3CrossProdMtx(class Vector3 const &)
 		0x4BEDE0	public: void Matrix34::Dot3x3CrossProdTranspose(class Vector3 const &)
 		0x4BEE90	public: void Matrix34::Normalize(void)
 		0x4BF010	public: float Matrix34::Determinant3x3(void)const 
 		0x4BF080	public: void Matrix34::Interpolate(class Matrix34 const &,class Matrix34 const &,float)
 		0x4BF150	public: void Matrix34::Print(char const *)const 
 		0x4BF1F0	public: class Vector3 Matrix34::SolveSVD(class Vector3 const &)const 
 		0x4BFD60	public: void Matrix34::Transform4(class Vector3 const *,class Vector4 *,int)const 
 		0x4BFEB0	public: void Vector3::Print(void)const 
 		0x4BFEE0	public: void Vector3::Print(char const *)const 
 		0x4BFF20	public: bool Vector3::Approach(class Vector3 const &,float,float)
 		0x4C0020	public: void Vector3::RotateAboutAxis(float,int)
 		0x4C00C0	public: void Vector3::GetVector2(int,class Vector2 &)const 
 		0x4C0160	public: void Vector3::RGBtoHSV(void)
 		0x4C0270	public: void Vector3::HSVtoRGB(void)
 		0x4C0390	public: void Vector3::RotateX(float)
 		0x4C03D0	public: void Vector3::RotateY(float)
 		0x4C0400	public: void Vector3::RotateZ(float)
 		0x4C0430	public: float Vector3::Angle(class Vector3 const &)const 
 		0x4C0500	public: float Vector3::FastAngle(class Vector3 const &)const 
 		0x4C0530	public: void Vector3::GetPolar(class Vector3 const &,class Vector4 *,class Vector3 *)const 
 		0x4C05D0	public: void Vector3::Extend(float)
 		0x4C0620	public: void Vector3::Extend(class Vector3 const &,float)
 		0x4C0730	public: void Matrix44::Identity(void)
 		0x4C0770	public: void Matrix44::Zero(void)
 		0x4C07B0	public: void Matrix44::Set(class Matrix44 const &)
 		0x4C0820	public: void Matrix44::Bezier(void)
 		0x4C0870	public: void Matrix44::Hermite(void)
 		0x4C08C0	public: void Matrix44::CatmullRom(void)
 		0x4C0920	public: void Matrix44::Transpose(void)
 		0x4C0970	public: void Matrix44::FromMatrix34(class Matrix34 const &)
 		0x4C09E0	public: void Matrix44::ToMatrix34(class Matrix34 &)const 
 		0x4C0A30	public: void Matrix44::Add(class Matrix44 const &)
 		0x4C0AD0	public: void Matrix44::Add(class Matrix44 const &,class Matrix44 const &)
 		0x4C0B70	public: void Matrix44::Subtract(class Matrix44 const &)
 		0x4C0C10	public: void Matrix44::Subtract(class Matrix44 const &,class Matrix44 const &)
 		0x4C0CB0	public: void Matrix44::AddScaled(class Matrix44 const &,float)
 		0x4C0D50	public: class Matrix44 & Matrix44::Dot(class Matrix44 const &)
 		0x4C0FC0	public: class Matrix44 & Matrix44::Dot(class Matrix44 const &,class Matrix44 const &)
 		0x4C1170	public: class Vector4 & Vector4::Dot(class Vector4 const &,class Matrix44 const &)
 		0x4C1200	public: class Vector4 & Vector4::Dot3x3(class Vector4 const &,class Matrix44 const &)
 		0x4C1260	public: void Matrix44::FastInverse(class Matrix44 const &)
 		0x4C1320	public: float Matrix44::Determinant(void)const 
 		0x4C1510	public: void Matrix44::InvertTo(class Matrix44 &)const 
 		0x4C1C00	public: class Matrix44 & Matrix44::MakeRotX(float)
 		0x4C1C50	public: class Matrix44 & Matrix44::MakeRotY(float)
 		0x4C1CA0	public: class Matrix44 & Matrix44::MakeRotZ(float)
 		0x4C1CF0	public: void Matrix44::Print(char const *)const 
 		0x4C1D60	public: void Matrix44::Transform4(class Vector3 const *,class Vector4 *,int)const 
 		0x4C1DF0	void __vectorDotMatrix(class Vector4 &,class Vector4 const &,class Matrix44 const &)
 		0x4C1E80	void ComputeBoundSphere(int,float const * const,unsigned int,class Vector4 &)
 		0x4C1ED0	void ComputeBoundInfo(int,float const * const,unsigned int,class Vector3 *,class Vector3 *,class Vector3 *,float *)
 		0x4C23F0	int FindImpactPolygonToSphere(class Vector3 const &,float,class Vector3 const *,int,class Vector3 const &,class Vector3 *,int *,class Vector3 *,float *)
 		0x4C28C0	int FindImpactEdgeToShaft(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,float,int *,class Vector3 *,float *,class Vector3 *)
 		0x4C2B30	bool IsPointBehindPlane(class Vector3 const &,class Vector3 const &,class Vector3 const &,float)
 		0x4C2B70	bool IsPointNearPlane(class Vector3 const &,class Vector3 const &,class Vector3 const &,float)
 		0x4C2BC0	bool IsPointInBox(class Vector3 const &,float,float,float)
 		0x4C2C20	int IsNearZero(float,float)
 		0x4C2C50	int FindClosestPointSegToPoint(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 *,float *)
 		0x4C2CD0	int FindClosestPointSegToOrigin(class Vector3 const &,class Vector3 const &,class Vector3 *,float *)
 		0x4C2DB0	float DistanceLineToLine(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 *,float)
 		0x4C2F00	float DistanceParallelLineToLine(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 *)
 		0x4C2FF0	float DistanceLineToYAxis(class Vector3 const &,class Vector3 const &,class Vector3 *)
 		0x4C30A0	float DistanceLineToPoint(class Vector3 const &,class Vector3 const &,class Vector3 const &)
 		0x4C3170	float FindTValueSegToPoint(class Vector3 const &,class Vector3 const &,class Vector3 const &)
 		0x4C31B0	float FindTValueSegToOrigin(class Vector3 const &,class Vector3 const &)
 		0x4C3230	bool FindTValuesSegToSeg(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,float *,float *)
 		0x4C3530	bool FindTValuesLineToLine(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,float *,float *)
 		0x4C3740	bool FindTValuesLineToYAxis(class Vector3 const &,class Vector3 const &,float,float,float *,float *)
 		0x4C3910	bool FindTValuesLineToBoxFace(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,float *,float *,int *,int *)
 		0x4C3C20	int SegmentToSphereIntersections(class Vector3 const &,class Vector3 const &,float,float *,float *)
 		0x4C3D80	int SegmentToHemisphereIntersections(class Vector3 const &,class Vector3 const &,float,float *,float *,bool)
 		0x4C3FA0	bool SegmentToDiskIntersection(class Vector3 const &,class Vector3 const &,float,float *)
 		0x4C4020	int SegmentToUprightCylIsects(class Vector3 const &,class Vector3 const &,float,float,float *,float *,float *,float *)
 		0x4C4190	int SegmentToInfCylIsects(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,float,float *,float *)
 		0x4C4380	int SegmentToBoxIntersections(class Vector3 const &,class Vector3 const &,float,float,float,float *,float *,class Vector3 *,class Vector3 *,int *,int *)
 		0x4C4740	int AddIntersection(float,float *,float *,class Vector3 const &,class Vector3 *,class Vector3 *,int,int,int *,int *)
 		0x4C4810	int AddIntersection(float,float *,float *,int,int *,int *,int)
 		0x4C4890	void OrderIntersections(float *,float *,float *,float *,int *,int *)
 		0x4C48D0	bool IsPointInRegion(float,float,class Vector3 const *,int)
 		0x4C49B0	bool CollidePlane(class Vector3 const &,class Vector3 const &,class Vector4 const &,float *)
 		0x4C4A10	bool CollideRayTriangle(class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,class Vector3 const &,float *)
 		0x4C4BE0	public: void Quaternion::Print(void)const 
 		0x4C4C20	public: void Quaternion::Print(char const *)const 
 		0x4C4C60	public: void Quaternion::Slerp(float,class Quaternion const &,class Quaternion const &)
 		0x4C4E60	public: void Quaternion::FromMatrix(class Matrix34 const &)
 		0x4C5020	public: void Quaternion::Multiply(class Quaternion const &,class Quaternion const &)
 		0x4C50B0	public: void Quaternion::Multiply(class Quaternion const &)
 		0x4C5150	public: void Quaternion::MultiplyInverse(class Quaternion const &)
 		0x4C51F0	void EnableNanSignal(bool)
 		0x4C5250	public: void Vector4::Print(void)const 
 		0x4C5290	public: void Vector4::Print(char const *)const 
 		0x4C52D0	public: void Vector4::ComputePlane(class Vector3 const &,class Vector3 const &,class Vector3 const &)
 		0x4C53B0	public: void Vector4::ComputePlane(class Vector3 const &,class Vector3 const &)
 		0x4C53F0	public: void Vector4::Min(class Vector4 const &,class Vector4 const &)
 		0x4C5460	public: void Vector4::Max(class Vector4 const &,class Vector4 const &)
 		0x4C54D0	public: int Vector4::Outcode(void)const 
 		0x4C5540	public: static void datAssetManager::SetPath(char const *)
 		0x4C55E0	public: static void datAssetManager::FullPath(char *,int,char const *,char const *)
 		0x4C56F0	public: static void datAssetManager::FullPath(char *,int,char const *,char const *,char const *)
 		0x4C5870	public: static class Stream * datAssetManager::Open(char const *,char const *,bool,bool)
 		0x4C58C0	public: static class Stream * datAssetManager::Open(char const *,char const *,char const *,bool,bool)
 		0x4C5910	public: static class Stream * datAssetManager::Create(char const *,char const *,bool)
 		0x4C5960	public: static class Stream * datAssetManager::Create(char const *,char const *,char const *,bool)
 		0x4C59B0	public: static bool datAssetManager::Exists(char const *,char const *)
 		0x4C59E0	public: static bool datAssetManager::Exists(char const *,char const *,char const *)
 		0x4C5A10	public: static char const * datAssetManager::FileName(char const *)
 		0x4C5A40	public: static void datAssetManager::BaseName(char const *,char *,int)
 		0x4C5A80	public: static int datAssetManager::EnumFiles(char const *,void (__cdecl*)(char const *,bool,void *),void *,bool)
 		0x4C5BB0	public: static void datArgParser::Init(void)
 		0x4C5BC0	public: static void datArgParser::Init(int,char * *)
 		0x4C5D10	public: static void datArgParser::RestoreFromArchive(char *)
 		0x4C5EC0	public: static int datArgParser::SaveToArchive(char *)
 		0x4C6110	public: static void datArgParser::Kill(void)
 		0x4C6120	public: static void datArgParser::AddReplace(char const *,char *)
 		0x4C6190	public: static bool datArgParser::Get(char const *)
 		0x4C61C0	public: static bool datArgParser::Get(char const *,unsigned int,int &)
 		0x4C6210	public: static bool datArgParser::Get(char const *,unsigned int,float &)
 		0x4C6260	public: static bool datArgParser::Get(char const *,unsigned int,char const * *)
 		0x4C62A0	public: static int datArgParser::GetNum(char const *)
 		0x4C62D0	log_alloc
 		0x4C6300	public: static void datTimeManager::Reset(void)
 		0x4C6340	public: static void datTimeManager::Update(void)
 		0x4C64F0	public: static void datTimeManager::SetTempOverSampling(bool,int)
 		0x4C6580	public: static void datTimeManager::RealTime(float)
 		0x4C65D0	public: static void datTimeManager::FixedFrame(float,unsigned int)
 		0x4C6630	public: HashTable::HashTable(int,bool,int)
 		0x4C6680	public: HashTable::~HashTable(void)
 		0x4C66B0	private: void HashTable::InitFixed(int,int)
 		0x4C6770	private: void HashTable::InitCommon(int)
 		0x4C67B0	public: void HashTable::Kill(void)
 		0x4C6850	public: static void HashTable::KillAll(void)
 		0x4C6870	public: void HashTable::MakePermanent(void)
 		0x4C68A0	public: void HashTable::operator=(class HashTable const &)
 		0x4C6900	public: class HashEntry & HashTable::GetEmptySlot(char const *,void *,class HashEntry *)
 		0x4C69A0	public: void HashTable::MakeEmpty(void)
 		0x4C69F0	public: bool HashTable::Insert(char const *,void *)
 		0x4C6B20	public: bool HashTable::Delete(char const *)
 		0x4C6C60	public: bool HashTable::Change(char const *,char const *)
 		0x4C6CA0	public: void * HashTable::Access(char const *)
 		0x4C6D10	public: bool HashTable::Access(char const *,void const * *)
 		0x4C6D80	public: char const * HashTable::AccessName(int)
 		0x4C6DA0	public: void * HashTable::AccessData(int)
 		0x4C6DC0	private: int HashTable::Hash(char const *)
 		0x4C6E40	private: int HashTable::ComputePrime(int)
 		0x4C6E90	private: void HashTable::Recompute(int)
 		0x4C6F80	private: class HashEntry * HashTable::GetEntry(int)
 		0x4C7000	public: bool HashTable::GetFirstEntry(class HashPosition &)
 		0x4C7050	public: bool HashTable::GetNextEntry(class HashPosition &)
 		0x4C70A0	private: FixedHashEntry::FixedHashEntry(void)
 		0x4C70B0	public: void * FixedHashEntry::`vector deleting destructor'(unsigned int)
 		0x4C7110	public: FixedHashEntry::~FixedHashEntry(void)
 		0x4C7120	public: static char const * datStack::GetTimestamp(void)
 		0x4C7130	void InitMap(void)
 		0x4C7470	public: static void datStack::LookupAddress(char *,int)
 		0x4C74F0	public: static void datStack::DoTraceback(int,int *,struct _iobuf *,char const *)
 		0x4C75C0	public: static void datStack::Traceback(int,struct _iobuf *)
 		0x4C75F0	public: static int datStack::LogTraceback(int *,int)
 		0x4C76B0	public: static void datStack::DumpTraceback(int *,int,struct _iobuf *)
 		0x4C7720	public: static int datStack::ExceptionFilter(struct _EXCEPTION_POINTERS *)
 		0x4C77C0	bool IsOnStack(void *)
 		0x4C77E0	public: static unsigned long Timer::Ticks(void)
 		0x4C7810	public: static unsigned int Timer::QuickTicks(void)
 		0x4C7840	public: Timer::Timer(void)
 		0x4C7980	public: static void Timer::BeginBenchmark(void)
 		0x4C79F0	public: static void Timer::EndBenchmark(void)
 		0x4C7A40	public: datCallback::datCallback(void)
 		0x4C7A50	public: datCallback::datCallback(void (Base::*)(void),class Base *)
 		0x4C7A80	public: datCallback::datCallback(void (Base::*)(void *),class Base *,void *)
 		0x4C7AA0	public: datCallback::datCallback(void (Base::*)(void *,void *),class Base *,void *)
 		0x4C7AC0	public: datCallback::datCallback(void (__cdecl*)(void))
 		0x4C7AF0	public: datCallback::datCallback(void (__cdecl*)(void *),void *)
 		0x4C7B20	public: datCallback::datCallback(void (__cdecl*)(void *,void *),void *)
 		0x4C7B50	public: void datCallback::Call(void *)
 		0x4C7BF0	void DebugLogInit(bool)
 		0x4C7C50	void DebugLogShutdown(void)
 		0x4C7C70	void DebugLog(int,void const *,int,bool)
 		0x4C7EA0	int LogStackTraceback(int *,int)
 		0x4C7F60	void DumpStackTraceback(int *,int)
 		0x4C7FB0	void HexDump(void *,int)
 		0x4C80B0	void FloatDump(void *,int)
 		0x4C8180	char * StringDuplicate(char const *)
 		0x4C81D0	char * formatf(char *,int,char const *,...)
 		0x4C8200	public: virtual Base::~Base(void)
 		0x4C8210	public: void datBaseTokenizer::Init(char const *,class Stream *)
 		0x4C8240	private: void datBaseTokenizer::PushBack(char const *,int)
 		0x4C8270	private: int datBaseTokenizer::GetTokenCh(void)
 		0x4C82B0	protected: void datBaseTokenizer::SkipComment(void)
 		0x4C82F0	public: int datBaseTokenizer::GetToken(char *,int)
 		0x4C8440	public: int datBaseTokenizer::GetBlock(char *,int)
 		0x4C8480	public: void datBaseTokenizer::MatchToken(char const *)
 		0x4C8500	public: bool datBaseTokenizer::CheckToken(char const *,bool)
 		0x4C8590	public: int datBaseTokenizer::GetTokenToChar(char *,int,char)
 		0x4C8650	public: void datBaseTokenizer::SkipToEndOfLine(void)
 		0x4C8670	public: void datBaseTokenizer::IgnoreToken(void)
 		0x4C8690	public: void datBaseTokenizer::Pop(void)
 		0x4C86D0	public: virtual bool datBaseTokenizer::Put(char)
 		0x4C8730	public: bool datBaseTokenizer::PutStr(char const *,...)
 		0x4C8770	public: virtual int datAsciiTokenizer::GetInt(void)
 		0x4C87D0	public: virtual float datAsciiTokenizer::GetFloat(void)
 		0x4C8830	public: virtual void datAsciiTokenizer::GetVector(class Vector2 &)
 		0x4C8860	public: virtual void datAsciiTokenizer::GetVector(class Vector3 &)
 		0x4C8890	public: virtual void datAsciiTokenizer::GetVector(class Vector4 &)
 		0x4C88D0	public: virtual void datAsciiTokenizer::GetDelimiter(char const *)
 		0x4C88E0	public: virtual int datAsciiTokenizer::MatchInt(char const *)
 		0x4C8900	public: virtual float datAsciiTokenizer::MatchFloat(char const *)
 		0x4C8920	public: virtual void datAsciiTokenizer::MatchVector(char const *,class Vector2 &)
 		0x4C8940	public: virtual void datAsciiTokenizer::MatchVector(char const *,class Vector3 &)
 		0x4C8960	public: virtual void datAsciiTokenizer::MatchVector(char const *,class Vector4 &)
 		0x4C8980	public: virtual bool datAsciiTokenizer::Put(char const *,unsigned int)
 		0x4C8A00	public: virtual bool datAsciiTokenizer::Put(int)
 		0x4C8A40	public: virtual bool datAsciiTokenizer::Put(float)
 		0x4C8A90	public: virtual bool datAsciiTokenizer::Put(class Vector2 const &)
 		0x4C8AF0	public: virtual bool datAsciiTokenizer::Put(class Vector3 const &)
 		0x4C8B50	public: virtual bool datAsciiTokenizer::Put(class Vector4 const &)
 		0x4C8BC0	public: virtual bool datAsciiTokenizer::PutDelimiter(char const *)
 		0x4C8BE0	public: virtual int datBinTokenizer::GetInt(void)
 		0x4C8C20	public: virtual float datBinTokenizer::GetFloat(void)
 		0x4C8C70	public: virtual void datBinTokenizer::GetVector(class Vector2 &)
 		0x4C8CB0	public: virtual void datBinTokenizer::GetVector(class Vector3 &)
 		0x4C8CF0	public: virtual void datBinTokenizer::GetVector(class Vector4 &)
 		0x4C8D30	public: virtual void datBinTokenizer::GetDelimiter(char const *)
 		0x4C8D40	public: virtual int datBinTokenizer::MatchInt(char const *)
 		0x4C8D50	public: virtual float datBinTokenizer::MatchFloat(char const *)
 		0x4C8D60	public: virtual void datBinTokenizer::MatchVector(char const *,class Vector2 &)
 		0x4C8D70	public: virtual void datBinTokenizer::MatchVector(char const *,class Vector3 &)
 		0x4C8D80	public: virtual void datBinTokenizer::MatchVector(char const *,class Vector4 &)
 		0x4C8D90	public: virtual bool datBinTokenizer::Put(char const *,unsigned int)
 		0x4C8DE0	public: virtual bool datBinTokenizer::Put(int)
 		0x4C8E00	public: virtual bool datBinTokenizer::Put(float)
 		0x4C8E20	public: virtual bool datBinTokenizer::Put(class Vector2 const &)
 		0x4C8E40	public: virtual bool datBinTokenizer::Put(class Vector3 const &)
 		0x4C8E60	public: virtual bool datBinTokenizer::Put(class Vector4 const &)
 		0x4C8E80	public: virtual bool datBinTokenizer::PutDelimiter(char const *)
 		0x4C8E90	public: datMultiTokenizer::datMultiTokenizer(void)
 		0x4C8EA0	public: class datBaseTokenizer & datMultiTokenizer::GetReadTokenizer(char const *,class Stream *,char const *,char const *)
 		0x4C8FB0	public: class datBaseTokenizer & datMultiTokenizer::GetWriteTokenizer(char const *,class Stream *,bool,char const *)
 		0x4C9000	public: datTokenizer::datTokenizer(void)
 		0x4C9010	public: datTokenizer::datTokenizer(char const *,class Stream *)
 		0x4C9040	public: static void datReplay::Reset(void)
 		0x4C9060	public: static int datReplay::GetByte(void)
 		0x4C9080	public: static int datReplay::GetInt(void)
 		0x4C90B0	public: static void datReplay::RecordByte(unsigned char)
 		0x4C90E0	public: static void datReplay::RecordInt(int)
 		0x4C9110	public: static bool datReplay::BeginRecord(class datMemStream *)
 		0x4C9150	public: static bool datReplay::BeginPlayback(class datMemStream *)
 		0x4C91B0	public: static void datReplay::Close(void)
 		0x4C91E0	public: static void datReplay::BeginFrame(void)
 		0x4C91F0	public: static bool datReplay::EndFrame(void)
 		0x4C9280	public: int datMemStream::Read(void *,int)
 		0x4C92D0	public: int datMemStream::Write(void const *,int)
 		0x4C9330	public: int datMemStream::GetCh(void)
 		0x4C9360	public: int datMemStream::PutCh(unsigned char)
 		0x4C9390	public: int datMemStream::Close(void)
 		0x4C93A0	public: int datMemStream::Size(void)
 		0x4C93B0	unsigned int __ComputeCpuSpeed(void)
 		0x4C9470	unsigned int ComputeCpuSpeed(void)
 		0x4C94D0	void DisablePopUpErrors(void)
 		0x4C94E0	void DisablePopUpQuits(void)
 		0x4C94F0	void EnablePopUpErrors(void)
 		0x4C9500	void EnablePopUpQuits(void)
 		0x4C9510	DefaultPrintString
 		0x4C9530	public: static void datOutput::CloseLog(void)
 		0x4C9550	public: static void datOutput::SetBeforeMsgBoxFunction(void (__cdecl*)(void))
 		0x4C9560	public: static void datOutput::SetAfterMsgBoxFunction(void (__cdecl*)(void))
 		0x4C9570	public: static void datOutput::CallBeforeMsgBoxFunction(void)
 		0x4C9580	public: static void datOutput::CallAfterMsgBoxFunction(void)
 		0x4C9590	public: static void datOutput::SetOutputMask(unsigned int)
 		0x4C95A0	public: static bool datOutput::OpenLog(char const *)
 		0x4C95F0	void DefaultPrinter(int,char const *,char *)
 		0x4C9720	void Printf(char const *,...)
 		0x4C9750	void Messagef(char const *,...)
 		0x4C9780	void Displayf(char const *,...)
 		0x4C97B0	void Warningf(char const *,...)
 		0x4C97E0	void Errorf(char const *,...)
 		0x4C9810	void Quitf(char const *,...)
 		0x4C9850	void Abortf(char const *,...)
 		0x4C98A0	nullsub_76
 		0x4C98D0	private: static class Stream * Stream::AllocStream(char const *,int,struct coreFileMethods const *)
 		0x4C9970	public: static void Stream::DumpOpenFiles(void)
 		0x4C99C0	public: static class Stream * Stream::Open(char const *,bool)
 		0x4C9A00	public: static class Stream * Stream::Create(char const *)
 		0x4C9A40	public: static class Stream * Stream::Open(char const *,struct coreFileMethods const *,bool)
 		0x4C9A70	public: static class Stream * Stream::Create(char const *,struct coreFileMethods const *)
 		0x4C9AA0	public: int Stream::Read(void *,int)
 		0x4C9BF0	public: int Stream::Write(void const *,int)
 		0x4C9D00	public: int Stream::GetCh(void)
 		0x4C9D30	public: int Stream::PutCh(unsigned char)
 		0x4C9D60	public: int Stream::Seek(int)
 		0x4C9DB0	public: int Stream::Tell(void)
 		0x4C9DC0	public: int Stream::Close(void)
 		0x4C9E00	public: int Stream::Size(void)
 		0x4C9E60	public: int Stream::Flush(void)
 		0x4C9ED0	void fprintf(class Stream *,char const *,...)
 		0x4C9F20	int fseek(class Stream *,int,int)
 		0x4C9F80	int fgets(char *,int,class Stream *)
 		0x4C9FF0	int fscanf(class Stream *,char const *,...)
 		0x4CA0A0	int memReadFile(int,void *,int)
 		0x4CA0B0	int memCloseFile(int)
 		0x4CA0D0	int memSizeFile(int)
 		0x4CA0E0	public: static class Stream * Stream::PreLoad(class Stream *)
 		0x4CA1B0	int coreRawOpenFile(char const *,bool)
 		0x4CA1F0	int coreRawCreateFile(char const *)
 		0x4CA220	int coreRawSeekFile(int,int,enum seekWhence)
 		0x4CA240	int coreRawWriteFile(int,void const *,int)
 		0x4CA270	int coreRawReadFile(int,void *,int)
 		0x4CA2A0	int coreRawCloseFile(int)
 		0x4CA2C0	int coreRawEnumFiles(char const *,void (__cdecl*)(char const *,bool,void *),void *)
 		0x4CA380	public: vehCarDamage::vehCarDamage(void)
 		0x4CA530	public: virtual vehCarDamage::~vehCarDamage(void)
 		0x4CA5F0	public: virtual char const * vehCarDamage::GetDirName(void)
 		0x4CA600	public: void vehCarDamage::Init(class vehCar *,char const *)
 		0x4CA8D0	private: void vehCarDamage::SpewSmoke(class asParticles *,float *,class Vector3 &,float)
 		0x4CAA40	public: virtual void vehCarDamage::Update(void)
 		0x4CAE60	public: virtual void vehCarDamage::Reset(void)
 		0x4CAE80	public: void vehCarDamage::ClearDamage(void)
 		0x4CAEC0	public: void vehCarDamage::AddDamage(float)
 		0x4CAEF0	private: void vehCarDamage::InsertImpact(struct ImpactCBData *,class phCollider *)
 		0x4CB140	private: void vehCarDamage::ApplyImpact(struct vehDamageImpactInfo *)
 		0x4CB350	public: static void vehCarDamage::Impact(class vehCarDamage *,struct ImpactCBData *)
 		0x4CB3E0	public: void vehCarDamage::SetGameCallback(class datCallback)
 		0x4CB400	public: virtual void vehCarDamage::FileIO(class datParser &)
 		0x4CB610	public: virtual void * vehCarDamage::`scalar deleting destructor'(unsigned int)
 		0x4CB640	public: virtual char * vehCarDamage::GetClassName(void)
 		0x4CB650	public: virtual float vehCarDamage::GetDamageModifier(class phCollider *)
 		0x4CB660	public: vehCarSim::vehCarSim(void)
 		0x4CB8E0	public: virtual vehCarSim::~vehCarSim(void)
 		0x4CBA70	public: virtual void vehCarSim::Reset(void)
 		0x4CBAF0	public: virtual char const * vehCarSim::GetDirName(void)
 		0x4CBB00	public: int vehCarSim::OnGround(void)
 		0x4CBB40	public: int vehCarSim::BottomedOut(void)
 		0x4CBB80	public: void vehCarSim::Init(char const *,class phColliderJointed *,class lvlInstance *)
 		0x4CBF50	public: void vehCarSim::SetWorldMatrix(void)
 		0x4CC050	public: void vehCarSim::RestoreImpactParams(void)
 		0x4CC080	public: void vehCarSim::SetHackedImpactParams(void)
 		0x4CC0B0	public: void vehCarSim::ReconfigureDrivetrain(void)
 		0x4CC0D0	public: void vehCarSim::ConfigureDrivetrain(void)
 		0x4CC4E0	public: void vehCarSim::UnconfigureDrivetrain(void)
 		0x4CC830	public: void vehCarSim::SetResetPos(class Vector3 const &)
 		0x4CC880	public: void vehCarSim::ClearDamage(void)
 		0x4CC890	public: float vehCarSim::GetSSSFactor(float)
 		0x4CC8E0	public: virtual void vehCarSim::Update(void)
 		0x4CCAB0	public: void vehCarSim::PlaybackReplay(void)
 		0x4CCB30	public: void vehCarSim::RecordReplay(void)
 		0x4CCC70	public: virtual void vehCarSim::FileIO(class datParser &)
 		0x4CCE80	public: virtual void * vehCarSim::`scalar deleting destructor'(unsigned int)
 		0x4CCEB0	public: virtual vehTransmission::~vehTransmission(void)
 		0x4CCEC0	public: virtual vehDrivetrain::~vehDrivetrain(void)
 		0x4CCED0	public: virtual vehWheel::~vehWheel(void)
 		0x4CCEE0	public: virtual vehAxle::~vehAxle(void)
 		0x4CCEF0	public: virtual vehSuspension::~vehSuspension(void)
 		0x4CCF00	public: virtual vehAero::~vehAero(void)
 		0x4CCF10	public: virtual char * vehCarSim::GetClassName(void)
 		0x4CCF20	public: vehCarModel::vehCarModel(void)
 		0x4CCF80	public: vehCarModel::~vehCarModel(void)
 		0x4CCFE0	public: void vehCarModel::Init(class vehCar *,char const *,int)
 		0x4CDA20	public: void vehCarModel::InitBound(char const *,bool)
 		0x4CDBF0	public: bool vehCarModel::GetTrailerHitch(class Vector3 *)
 		0x4CDC50	protected: bool vehCarModel::InitBreakable(class vehBreakableMgr *,char const *,char const *,int,int)
 		0x4CDCA0	public: void vehCarModel::EjectOneshot(void)
 		0x4CDF00	protected: bool vehCarModel::GetSurfaceColor(class modStatic *,class Vector3 &)
 		0x4CDF60	protected: void vehCarModel::InitSirenLight(char const *,char const *,int)
 		0x4CDFD0	public: virtual void vehCarModel::Reset(void)
 		0x4CDFE0	public: virtual unsigned int vehCarModel::SizeOf(void)
 		0x4CDFF0	public: void vehCarModel::ClearDamage(void)
 		0x4CE040	public: virtual void vehCarModel::Draw(int)
 		0x4CE840	public: void vehCarModel::DrawPart(int,int,class Matrix34 const &,class modShader *)
 		0x4CE880	public: void vehCarModel::DrawPart(class modStatic *,class Matrix34 const &,class modShader *)
 		0x4CE940	public: virtual void vehCarModel::DrawShadow(void)
 		0x4CEA90	public: virtual void vehCarModel::DrawShadowMap(void)
 		0x4CEB90	public: virtual void vehCarModel::DrawGlow(void)
 		0x4CED50	public: void vehCarModel::DrawHeadlights(bool)
 		0x4CEF50	public: virtual class Vector3 const & vehCarModel::GetPosition(void)
 		0x4CEF80	public: virtual class Vector3 const & vehCarModel::GetVelocity(void)
 		0x4CEF90	public: virtual class Matrix34 const & vehCarModel::GetMatrix(class Matrix34 &)
 		0x4CEFA0	public: virtual void vehCarModel::SetMatrix(class Matrix34 const &)
 		0x4CEFC0	public: virtual class dgPhysEntity * vehCarModel::GetEntity(void)
 		0x4CEFD0	public: virtual class dgPhysEntity * vehCarModel::AttachEntity(void)
 		0x4CEFE0	public: void vehCarModel::BreakElectrics(class Vector3 const &)
 		0x4CF050	public: void vehCarModel::SetVisible(bool)
 		0x4CF070	public: bool vehCarModel::GetVisible(void)
 		0x4CF080	public: virtual void vehCarModel::DrawReflected(float)
 		0x4CF090	public: void * ltLight::`vector deleting destructor'(unsigned int)
 		0x4CF0F0	public: vehTransmission::vehTransmission(void)
 		0x4CF200	public: virtual void vehTransmission::Reset(void)
 		0x4CF220	public: void vehTransmission::ComputeConstants(void)
 		0x4CF530	private: float vehTransmission::GearRatioFromMPH(float)
 		0x4CF560	public: void vehTransmission::Init(class vehCarSim *)
 		0x4CF570	public: int vehTransmission::Upshift(void)
 		0x4CF5B0	public: int vehTransmission::Downshift(void)
 		0x4CF600	public: virtual void vehTransmission::Update(void)
 		0x4CF6B0	public: void vehTransmission::Automatic(int)
 		0x4CF6C0	public: void vehTransmission::SetReverse(void)
 		0x4CF6D0	public: void vehTransmission::SetNeutral(void)
 		0x4CF6E0	public: void vehTransmission::SetForward(void)
 		0x4CF700	public: int vehTransmission::SetCurrentGear(int)
 		0x4CF740	public: virtual void vehTransmission::FileIO(class datParser &)
 		0x4CF850	public: virtual void * vehTransmission::`scalar deleting destructor'(unsigned int)
 		0x4CF880	public: virtual char * vehTransmission::GetClassName(void)
 		0x4CF890	public: aiAmbientVehicleAudio::aiAmbientVehicleAudio(void)
 		0x4CF8E0	public: virtual aiAmbientVehicleAudio::~aiAmbientVehicleAudio(void)
 		0x4CF8F0	public: void aiAmbientVehicleAudio::Init(char *,class Vector3 *)
 		0x4CF9B0	public: void aiAmbientVehicleAudio::Reset(void)
 		0x4CF9D0	public: virtual void aiAmbientVehicleAudio::AssignSounds(void)
 		0x4CFA50	public: virtual void aiAmbientVehicleAudio::UnAssignSounds(int)
 		0x4CFAB0	public: bool aiAmbientVehicleAudio::PlayAvoidanceHorn(void)
 		0x4CFAD0	public: void aiAmbientVehicleAudio::PlayImpactHorn(float)
 		0x4CFAF0	public: void aiAmbientVehicleAudio::UpdateHorn(void)
 		0x4CFB10	public: class AudImpact * aiAmbientVehicleAudio::GetAudImpactPtr(void)
 		0x4CFB20	public: virtual void aiAmbientVehicleAudio::UpdateAudio(void)
 		0x4CFB90	public: int aiAmbientVehicleAudio::UpdateAudio(float)
 		0x4CFCC0	public: static void aiAmbientVehicleAudio::InitStatics(void)
 		0x4CFD00	public: static void aiAmbientVehicleAudio::DeallocateStatics(void)
 		0x4CFF00	public: static void aiAmbientVehicleAudio::UpdateStatics(float)
 		0x4CFF30	private: static void aiAmbientVehicleAudio::UpdateVoices(int,float)
 		0x4CFF70	public: static void aiAmbientVehicleAudio::SetCSVCatString(char *)
 		0x4CFFA0	public: static void aiAmbientVehicleAudio::LoadNumVFileChoices(char *)
 		0x4CFFE0	public: void aiAmbientVehicleAudio::EchoOn(void)
 		0x4D0030	public: void aiAmbientVehicleAudio::EchoOff(void)
 		0x4D0060	private: void aiAmbientVehicleAudio::UpdateEcho(void)
 		0x4D0090	public: void aiAmbientVehicleAudio::PlayImpactReaction(float)
 		0x4D00B0	public: void aiAmbientVehicleAudio::PlayAvoidanceReaction(float)
 		0x4D00D0	public: bool aiAmbientVehicleAudio::LoadEngine(char *,char *)
 		0x4D0300	public: bool aiAmbientVehicleAudio::LoadHorn(char *,char *)
 		0x4D0530	public: bool aiAmbientVehicleAudio::LoadVoices(char *,char *,bool)
 		0x4D07B0	public: bool aiAmbientVehicleAudio::LoadImpacts(char *,char *)
 		0x4D0B00	void DeallocateAudioData(class aiEngineAudio * * *,int *)
 		0x4D0B70	void DeallocateAudioData(class AudCreature * * *,int *)
 		0x4D0BE0	void DeallocateAudioData(class AudImpact * * *,int *)
 		0x4D0C50	public: void * vehHornAudio::`scalar deleting destructor'(unsigned int)
 		0x4D0C80	public: static void vehCarAudioContainer::SetSirenCSVName(char const *)
 		0x4D0CB0	public: static void vehCarAudioContainer::RegisterTypes(char const *)
 		0x4D0E30	private: static void vehCarAudioContainer::RegisterSemiNames(class Stream *,char *)
 		0x4D0F10	private: static void vehCarAudioContainer::RegisterPoliceNames(class Stream *,char *)
 		0x4D0FF0	public: static void vehCarAudioContainer::InitStatics(void)
 		0x4D1020	public: static void vehCarAudioContainer::DeallocateStatics(void)
 		0x4D10F0	public: vehCarAudioContainer::vehCarAudioContainer(void)
 		0x4D1110	public: vehCarAudioContainer::vehCarAudioContainer(char const *,class vehCarSim *,class vehCarDamage *,int)
 		0x4D11D0	public: void vehCarAudioContainer::Init(char const *,class vehCarSim *,class vehCarDamage *,int)
 		0x4D12E0	public: void vehCarAudioContainer::InitPolice(char const *,class vehCarSim *,class vehCarDamage *,int)
 		0x4D13D0	public: void vehCarAudioContainer::InitSemi(char const *,class vehCarSim *,class vehCarDamage *,int)
 		0x4D14E0	public: void vehCarAudioContainer::InitNitro(char const *,class vehCarSim *,class vehCarDamage *,int)
 		0x4D15F0	public: vehCarAudioContainer::~vehCarAudioContainer(void)
 		0x4D1660	public: void vehCarAudioContainer::Set2DPan(float)
 		0x4D16C0	public: bool vehCarAudioContainer::Is3D(void)
 		0x4D16F0	public: bool vehCarAudioContainer::IsAirBorne(void)
 		0x4D1730	public: class AudImpact * vehCarAudioContainer::GetAudImpactPtr(void)
 		0x4D1770	public: class vehCarAudio * vehCarAudioContainer::GetCarAudioPtr(void)
 		0x4D1780	public: class vehNitroCarAudio * vehCarAudioContainer::GetNitroCarAudioPtr(void)
 		0x4D1790	public: class vehPoliceCarAudio * vehCarAudioContainer::GetPoliceCarAudioPtr(void)
 		0x4D17A0	public: class vehSemiCarAudio * vehCarAudioContainer::GetSemiCarAudioPtr(void)
 		0x4D17B0	public: bool vehCarAudioContainer::IsPlayer(void)
 		0x4D17C0	public: void vehCarAudioContainer::PlayHorn(void)
 		0x4D1800	public: void vehCarAudioContainer::StopHorn(void)
 		0x4D1840	public: void vehCarAudioContainer::Set3D(bool)
 		0x4D1890	public: void vehCarAudioContainer::PlayNitro(void)
 		0x4D18A0	public: void vehCarAudioContainer::StopNitro(void)
 		0x4D18B0	public: void vehCarAudioContainer::StartSiren(void)
 		0x4D18C0	public: void vehCarAudioContainer::StopSiren(void)
 		0x4D18D0	public: void vehCarAudioContainer::RemoveNetVehicleAudio(void)
 		0x4D1910	public: void vehCarAudioContainer::SilenceEngine(int)
 		0x4D1980	public: void vehCarAudioContainer::Update(void)
 		0x4D19C0	public: void vehCarAudioContainer::Reset(void)
 		0x4D1A00	public: static bool vehCarAudioContainer::IsSemiOrBus(char const *)
 		0x4D1A70	public: static bool vehCarAudioContainer::IsPolice(char const *)
 		0x4D1C00	public: vehWheelPtx::vehWheelPtx(void)
 		0x4D1C60	public: virtual vehWheelPtx::~vehWheelPtx(void)
 		0x4D1CC0	public: static void vehWheelPtx::ConstructClass(char const *)
 		0x4D1D90	public: static void vehWheelPtx::DestroyClass(void)
 		0x4D1DC0	public: virtual void vehWheelPtx::Reset(void)
 		0x4D1DD0	public: void vehWheelPtx::Init(class vehCarSim *)
 		0x4D1E40	public: virtual void vehWheelPtx::Update(void)
 		0x4D1E90	public: void vehWheelPtx::UpdateWheel(class vehWheel *)
 		0x4D1EF0	public: void vehWheelPtx::Blast(class vehWheel *,float,int,int)
 		0x4D2160	public: virtual void * vehWheelPtx::`scalar deleting destructor'(unsigned int)
 		0x4D2190	public: vehWheel::vehWheel(void)
 		0x4D22E0	public: virtual void vehWheel::Reset(void)
 		0x4D23F0	public: void vehWheel::ComputeConstants(void)
 		0x4D2490	public: void vehWheel::AddNormalLoad(float)
 		0x4D24C0	public: void vehWheel::SetNormalLoad(float)
 		0x4D25D0	private: float vehWheel::ComputeFriction(float,float *)
 		0x4D2690	public: void vehWheel::Init(class vehCarSim *,char const *,char *,class Vector3,class phInertialCS *,int,int)
 		0x4D2720	private: void vehWheel::CalcSuspensionForce(float,bool,float)
 		0x4D2A00	public: void vehWheel::ComputeDwtdw(float,float *,float *,float *)
 		0x4D3440	private: float vehWheel::GetBumpDisplacement(float)
 		0x4D34E0	public: virtual void vehWheel::Update(void)
 		0x4D3F60	public: int vehWheel::GetSurfaceSound(void)
 		0x4D3F80	public: void vehWheel::SetInputs(float,float,float)
 		0x4D4030	public: float vehWheel::GetVisualDispVert(void)
 		0x4D4090	public: float vehWheel::GetVisualDispLat(void)
 		0x4D40D0	public: float vehWheel::GetVisualDispLong(void)
 		0x4D4110	public: void vehWheel::CopyVars(class vehWheel *)
 		0x4D41C0	public: virtual void vehWheel::FileIO(class datParser &)
 		0x4D4390	public: virtual void * vehWheel::`scalar deleting destructor'(unsigned int)
 		0x4D43C0	public: virtual char * vehWheel::GetClassName(void)
 		0x4D43D0	public: vehPoliceCarAudio::vehPoliceCarAudio(class vehCarSim *,class vehCarDamage *,char const *,char const *,bool)
 		0x4D44C0	public: virtual vehPoliceCarAudio::~vehPoliceCarAudio(void)
 		0x4D4590	private: void vehPoliceCarAudio::DeallocateSirenPlayInfo(struct tagSirenData *)
 		0x4D45F0	public: void vehPoliceCarAudio::EchoOn(void)
 		0x4D4670	public: void vehPoliceCarAudio::EchoOff(void)
 		0x4D46B0	public: void vehPoliceCarAudio::UpdateEcho(void)
 		0x4D46F0	public: void vehPoliceCarAudio::Init(class vehCarSim *,class vehCarDamage *,char const *,char const *,bool)
 		0x4D4730	private: void vehPoliceCarAudio::Load(char const *)
 		0x4D4800	private: void vehPoliceCarAudio::ReadSirenData(class Stream *)
 		0x4D49E0	private: void vehPoliceCarAudio::ReadSirenData(struct tagSirenData *,char *)
 		0x4D4A50	private: void vehPoliceCarAudio::ReadSirenPlayInfo(struct tagSirenData *,char *)
 		0x4D4B00	public: int vehPoliceCarAudio::ExplosionIsPlaying(void)
 		0x4D4B20	public: void vehPoliceCarAudio::StartSiren(int)
 		0x4D4C20	public: void vehPoliceCarAudio::StopSiren(void)
 		0x4D4C90	public: void vehPoliceCarAudio::PlayExplosion(void)
 		0x4D4D50	public: void vehPoliceCarAudio::DamageSiren(void)
 		0x4D4E40	public: int vehPoliceCarAudio::UpdateSiren(float,float,float)
 		0x4D4F60	public: void vehPoliceCarAudio::UpdateSiren(void)
 		0x4D4FB0	private: void vehPoliceCarAudio::FluctuateSiren(void)
 		0x4D5060	public: int vehPoliceCarAudio::UpdateAudio3D(float)
 		0x4D50B0	public: void vehPoliceCarAudio::UpdateExplosion(float,float)
 		0x4D5120	public: void vehPoliceCarAudio::PlayVoice(void)
 		0x4D5130	public: virtual void vehPoliceCarAudio::AssignSounds(void)
 		0x4D5220	public: virtual void vehPoliceCarAudio::UnAssignSounds(int)
 		0x4D5290	public: void vehPoliceCarAudio::Reset(void)
 		0x4D52A0	public: virtual void vehPoliceCarAudio::UpdateAudio(void)
 		0x4D52F0	public: void vehPoliceCarAudio::UpdateAudio3D(void)
 		0x4D53B0	public: void vehPoliceCarAudio::UpdateAudioNon3D(void)
 		0x4D5400	public: short vehPoliceCarAudio::RandomizeNumber(void)
 		0x4D5440	public: static int vehPoliceCarAudio::GetNumCopsPursuingPlayer(void)
 		0x4D5450	public: virtual void vehPoliceCarAudio::SetNon3DParams(void)
 		0x4D54F0	public: void vehPoliceCarAudio::Set2DPan(float)
 		0x4D5570	public: virtual void vehPoliceCarAudio::Set3DParams(void)
 		0x4D5580	public: void vehPoliceCarAudio::RemoveFromManager(void)
 		0x4D5590	public: virtual void vehPoliceCarAudio::Update(void)
 		0x4D56C0	public: vehFeedback::vehFeedback(void)
 		0x4D5740	public: virtual vehFeedback::~vehFeedback(void)
 		0x4D5750	public: class ioPad * vehFeedback::GetPad(void)
 		0x4D5760	public: void vehFeedback::SetPad(class ioPad *)
 		0x4D5770	public: int vehFeedback::GetPadID(void)
 		0x4D5780	public: void vehFeedback::SetPadID(int)
 		0x4D57A0	public: virtual int vehFeedback::SetFeedback(bool)
 		0x4D57B0	public: virtual int vehFeedback::SetTimingUnit(float)
 		0x4D57E0	public: virtual int vehFeedback::GetNumActuators(void)
 		0x4D57F0	public: virtual int vehFeedback::SetActuatorValue(int,float)
 		0x4D5830	public: virtual int vehFeedback::PlayFeedbackSample(int,int,float *,int *)
 		0x4D58B0	public: virtual int vehFeedback::PlayFeedbackSampleID(int)
 		0x4D5910	public: virtual int vehFeedback::ClearAllSamples(bool)
 		0x4D5980	public: virtual float vehFeedback::GetNextUnit(int)
 		0x4D5A80	public: virtual int vehFeedback::Update(void)
 		0x4D5B50	public: virtual void * vehFeedback::`scalar deleting destructor'(unsigned int)
 		0x4D5B80	public: vehGyro::vehGyro(void)
 		0x4D5BC0	public: virtual char const * vehGyro::GetDirName(void)
 		0x4D5BD0	public: void vehGyro::Init(class vehCarSim *,char const *)
 		0x4D5C00	public: virtual void vehGyro::Update(void)
 		0x4D5EE0	public: virtual void vehGyro::FileIO(class datParser &)
 		0x4D5F60	public: virtual void * vehGyro::`scalar deleting destructor'(unsigned int)
 		0x4D5F90	public: virtual vehGyro::~vehGyro(void)
 		0x4D5FA0	public: virtual char * vehGyro::GetClassName(void)
 		0x4D5FB0	public: vehStuck::vehStuck(void)
 		0x4D6060	public: virtual void vehStuck::Reset(void)
 		0x4D6080	public: virtual char const * vehStuck::GetDirName(void)
 		0x4D6090	public: void vehStuck::Init(class vehCarSim *,char const *)
 		0x4D60C0	public: void vehStuck::Impact(void)
 		0x4D6100	public: int vehStuck::Pegged(void)
 		0x4D6140	public: virtual void vehStuck::Update(void)
 		0x4D6510	public: virtual void vehStuck::FileIO(class datParser &)
 		0x4D65B0	public: virtual void * vehStuck::`scalar deleting destructor'(unsigned int)
 		0x4D65E0	public: virtual vehStuck::~vehStuck(void)
 		0x4D65F0	public: virtual char * vehStuck::GetClassName(void)
 		0x4D6600	public: vehSiren::vehSiren(void)
 		0x4D6630	public: vehSiren::~vehSiren(void)
 		0x4D6680	public: bool vehSiren::Init(void)
 		0x4D6740	public: bool vehSiren::AddLight(class Vector3 const &,class Vector3 const &)
 		0x4D6820	public: void vehSiren::Reset(void)
 		0x4D6830	public: void vehSiren::Update(void)
 		0x4D6880	public: void vehSiren::Draw(class Matrix34 const &)
 		0x4D6A00	public: vehSplash::vehSplash(void)
 		0x4D6A70	public: virtual void vehSplash::Reset(void)
 		0x4D6A80	public: void vehSplash::Init(class phInertialCS *,class Vector3 const &,class Vector3 const &)
 		0x4D6BD0	public: void vehSplash::Activate(float)
 		0x4D6BF0	public: virtual void vehSplash::Update(void)
 		0x4D6F00	public: virtual void * vehSplash::`scalar deleting destructor'(unsigned int)
 		0x4D6F30	public: virtual vehSplash::~vehSplash(void)
 		0x4D6F40	public: vehTrailer::vehTrailer(void)
 		0x4D71A0	public: virtual vehTrailer::~vehTrailer(void)
 		0x4D72E0	public: virtual char const * vehTrailer::GetDirName(void)
 		0x4D72F0	public: void vehTrailer::Init(char const *,class Vector3 const &,class vehCarSim *,int)
 		0x4D77D0	public: virtual void vehTrailerInstance::SetMatrix(class Matrix34 const &)
 		0x4D77F0	public: virtual class Matrix34 const & vehTrailerInstance::GetMatrix(class Matrix34 &)
 		0x4D7810	public: virtual class Vector3 const & vehTrailerInstance::GetPosition(void)
 		0x4D7820	public: virtual class dgPhysEntity * vehTrailerInstance::GetEntity(void)
 		0x4D7830	public: virtual class dgPhysEntity * vehTrailerInstance::AttachEntity(void)
 		0x4D7840	public: virtual class Vector3 const & vehTrailerInstance::GetVelocity(void)
 		0x4D7850	public: virtual unsigned int vehTrailerInstance::SizeOf(void)
 		0x4D7860	public: virtual class lvlInstance * vehTrailer::GetInst(void)
 		0x4D7870	public: virtual bool vehTrailer::RequiresTerrainCollision(void)
 		0x4D7980	public: int vehTrailer::BottomedOut(void)
 		0x4D79C0	public: virtual void vehTrailer::Reset(void)
 		0x4D7B00	public: virtual void vehTrailer::Update(void)
 		0x4D7C40	public: virtual void vehTrailer::PostUpdate(void)
 		0x4D7C50	public: void vehTrailer::SetCarHitchOffset(void)
 		0x4D7C80	public: void vehTrailer::SetTrailerHitchOffset(void)
 		0x4D7CB0	public: virtual void vehTrailer::FileIO(class datParser &)
 		0x4D7D90	public: virtual bool vehTrailer::Save(void)
 		0x4D7DC0	public: virtual bool vehTrailer::Load(void)
 		0x4D7DF0	public: void vehTrailerInstance::Init(char const *,class Vector3 const &,int)
 		0x4D7F20	public: virtual void vehTrailerInstance::Draw(int)
 		0x4D81F0	public: virtual void vehTrailerInstance::DrawShadow(void)
 		0x4D8320	public: virtual void vehTrailerInstance::DrawShadowMap(void)
 		0x4D8420	public: bool vehTrailerInstance::GetTrailerHitch(class Vector3 *)
 		0x4D84B0	public: virtual void * vehTrailer::`vector deleting destructor'(unsigned int)
 		0x4D84E0	j_??1lvlInstance@@QAE@XZ_0
 		0x4D84F0	[thunk]:public: virtual void * vehTrailer::`vector deleting destructor'`adjustor{180}' (unsigned int)
 		0x4D8500	[thunk]:public: virtual void vehTrailer::Update`adjustor{180}' (void)
 		0x4D8510	public: virtual char * vehTrailer::GetClassName(void)
 		0x4D8520	public: virtual class phInertialCS * vehTrailer::GetICS(void)
 		0x4D8530	public: vehBreakable::vehBreakable(class modStatic * *,class Matrix34 &,int,int,int)
 		0x4D8580	public: vehBreakableMgr::vehBreakableMgr(void)
 		0x4D85B0	public: vehBreakableMgr::~vehBreakableMgr(void)
 		0x4D85E0	public: bool vehBreakableMgr::Init(class Matrix34 *)
 		0x4D8600	public: class vehBreakable * vehBreakableMgr::Create(char const *,char const *,class modStatic * *,int,int)
 		0x4D86A0	public: void vehBreakableMgr::Add(char const *,char const *,class modStatic * *,int,int)
 		0x4D86F0	public: class vehBreakable * vehBreakableMgr::Get(int)
 		0x4D8710	public: void vehBreakableMgr::Reset(void)
 		0x4D8770	public: void vehBreakableMgr::Update(void)
 		0x4D8780	public: void vehBreakableMgr::Draw(class Matrix34 const &,class modShader *,int)
 		0x4D8890	public: void vehBreakableMgr::DrawCityLit(class Matrix34 const &,class modShader *,int)
 		0x4D88A0	public: void vehBreakableMgr::Impact(float,class Vector3 const &,int)
 		0x4D8940	public: void vehBreakableMgr::Eject(class vehBreakable *,int)
 		0x4D8BB0	public: void vehBreakableMgr::EjectAll(int)
 		0x4D8BE0	public: void vehBreakable::Add(class vehBreakable *)
 		0x4D8C10	public: vehEngine::vehEngine(void)
 		0x4D8CD0	public: virtual vehEngine::~vehEngine(void)
 		0x4D8CE0	public: virtual void vehEngine::Reset(void)
 		0x4D8D20	public: void vehEngine::Init(class vehCarSim *,char const *,char const *)
 		0x4D8DC0	public: void vehEngine::ComputeConstants(void)
 		0x4D8E20	public: float vehEngine::CalcTorqueAtFullThrottle(float)
 		0x4D8EA0	public: float vehEngine::CalcTorqueAtZeroThrottle(void)
 		0x4D8ED0	public: float vehEngine::CalcTorque(float)
 		0x4D8F10	public: float vehEngine::CalcHPAtFullThrottle(float)
 		0x4D8F30	public: virtual void vehEngine::Update(void)
 		0x4D9240	public: virtual void vehEngine::FileIO(class datParser &)
 		0x4D92E0	public: virtual void * vehEngine::`scalar deleting destructor'(unsigned int)
 		0x4D9310	public: virtual char * vehEngine::GetClassName(void)
 		0x4D9320	public: vehAero::vehAero(void)
 		0x4D9360	public: virtual void vehAero::Update(void)
 		0x4D96E0	public: virtual void vehAero::FileIO(class datParser &)
 		0x4D9760	public: virtual void * vehAero::`scalar deleting destructor'(unsigned int)
 		0x4D9790	public: virtual char * vehAero::GetClassName(void)
 		0x4D97A0	public: vehSuspension::vehSuspension(void)
 		0x4D9810	public: void vehSuspension::Init(class vehCarSim *,char const *,char const *,class vehWheel *)
 		0x4D98B0	public: virtual void vehSuspension::Update(void)
 		0x4D9920	public: void vehSuspension::Copy(class vehSuspension const &)
 		0x4D9950	public: virtual void * vehSuspension::`scalar deleting destructor'(unsigned int)
 		0x4D9980	public: virtual char * vehSuspension::GetClassName(void)
 		0x4D9990	public: vehAxle::vehAxle(void)
 		0x4D9A20	public: void vehAxle::ComputeConstants(void)
 		0x4D9A50	public: void vehAxle::Init(class vehCarSim *,char const *,char const *,class vehWheel *,class vehWheel *)
 		0x4D9B20	public: virtual void vehAxle::Update(void)
 		0x4D9CA0	public: virtual void vehAxle::FileIO(class datParser &)
 		0x4D9CF0	public: virtual void * vehAxle::`scalar deleting destructor'(unsigned int)
 		0x4D9D20	public: virtual char * vehAxle::GetClassName(void)
 		0x4D9D60	public: vehDrivetrain::vehDrivetrain(void)
 		0x4D9DD0	public: void vehDrivetrain::Init(class vehCarSim *)
 		0x4D9DE0	public: void vehDrivetrain::CopyVars(class vehDrivetrain *)
 		0x4D9E00	public: virtual void vehDrivetrain::Reset(void)
 		0x4D9E20	public: void vehDrivetrain::Attach(void)
 		0x4D9E40	public: void vehDrivetrain::Detach(void)
 		0x4D9E50	public: int vehDrivetrain::AddWheel(class vehWheel *)
 		0x4D9E90	public: virtual void vehDrivetrain::Update(void)
 		0x4DA570	public: virtual void vehDrivetrain::FileIO(class datParser &)
 		0x4DA5D0	public: virtual void * vehDrivetrain::`scalar deleting destructor'(unsigned int)
 		0x4DA600	public: virtual char * vehDrivetrain::GetClassName(void)
 		0x4DA610	public: vehBound::vehBound(void)
 		0x4DA680	public: vehBound::~vehBound(void)
 		0x4DA6E0	public: void vehBound::Init(void)
 		0x4DA700	public: virtual void vehBound::SetFriction(float)
 		0x4DA710	public: virtual void vehBound::SetElasticity(float)
 		0x4DA720	public: aiEngineAudio::aiEngineAudio(void)
 		0x4DA740	public: aiEngineAudio::aiEngineAudio(class aiEngineAudio *)
 		0x4DA820	public: aiEngineAudio::~aiEngineAudio(void)
 		0x4DA8D0	public: static int aiEngineAudio::Load(class aiEngineAudio * *,char *,char *,int *)
 		0x4DA990	public: static void aiEngineAudio::AddToHash(char *,int)
 		0x4DA9D0	private: int aiEngineAudio::ReadCSV(class Stream *)
 		0x4DAC10	public: void aiEngineAudio::EchoOn(float)
 		0x4DAC40	public: void aiEngineAudio::EchoOff(void)
 		0x4DAC50	public: void aiEngineAudio::UpdateEcho(void)
 		0x4DAC60	public: void aiEngineAudio::AssignSounds(int)
 		0x4DAC80	public: void aiEngineAudio::UnAssignSounds(void)
 		0x4DACA0	public: void aiEngineAudio::CalculatePitch(float,float,int)
 		0x4DAD30	public: void aiEngineAudio::UpdateDoppler(float,float,float)
 		0x4DAEC0	public: vehHornAudio::vehHornAudio(void)
 		0x4DAEF0	public: vehHornAudio::vehHornAudio(class vehHornAudio *)
 		0x4DB020	public: vehHornAudio::~vehHornAudio(void)
 		0x4DB080	public: void vehHornAudio::AllocTiming(void)
 		0x4DB130	public: class vehHornAudioTiming * vehHornAudio::GetHornAudioTimingPtr(int)
 		0x4DB140	public: int vehHornAudio::GetNumTimings(void)
 		0x4DB150	public: void vehHornAudio::UpdateDoppler(float,float,float)
 		0x4DB1C0	public: bool vehHornAudio::IsPlaying(void)
 		0x4DB1E0	public: bool vehHornAudio::PlayAvoidance(void)
 		0x4DB280	public: void vehHornAudio::PlayImpact(float)
 		0x4DB310	public: void vehHornAudio::Reset(void)
 		0x4DB320	public: void vehHornAudio::AssignSounds(int)
 		0x4DB350	public: void vehHornAudio::UnAssignSounds(void)
 		0x4DB3D0	public: static int vehHornAudio::Load(class vehHornAudio * *,char *,char *,int *)
 		0x4DB490	public: static void vehHornAudio::AddToHash(char *,int)
 		0x4DB4D0	private: int vehHornAudio::ReadCSV(class Stream *)
 		0x4DB680	public: void vehHornAudio::Update(void)
 		0x4DB6A0	public: void vehHornAudio::EchoOn(float)
 		0x4DB6D0	public: void vehHornAudio::EchoOff(void)
 		0x4DB6E0	public: void vehHornAudio::UpdateEcho(void)
 		0x4DB810	public: vehCarAudio::vehCarAudio(class vehCarSim *,class vehCarDamage *,char const *,bool,bool)
 		0x4DB890	public: virtual vehCarAudio::~vehCarAudio(void)
 		0x4DB900	public: void vehCarAudio::Init(class vehCarSim *,class vehCarDamage *,char const *,bool,bool,bool)
 		0x4DBB50	public: int vehCarAudio::GetCurrentGear(void)
 		0x4DBB60	public: void vehCarAudio::UpdateGear(void)
 		0x4DBBB0	public: virtual void vehCarAudio::UpdateAudio(void)
 		0x4DBC10	public: int vehCarAudio::UpdateAudio3D(void)
 		0x4DBCB0	public: void vehCarAudio::UpdateAudioNon3D(void)
 		0x4DBD00	public: int vehCarAudio::UpdateAudio3D(float)
 		0x4DBE30	public: void vehCarAudio::Reset(void)
 		0x4DBE40	public: virtual void vehCarAudio::AssignSounds(void)
 		0x4DBF80	public: virtual void vehCarAudio::UnAssignSounds(int)
 		0x4DC000	public: void vehCarAudio::SetMinAmpSpeed(float)
 		0x4DC020	public: int vehCarAudio::Load(char const *,bool)
 		0x4DC1C0	public: void vehCarAudio::RemoveFromManager(void)
 		0x4DC1D0	public: void vehCarAudio::PlayHorn(void)
 		0x4DC210	public: void vehCarAudio::StopHorn(void)
 		0x4DC240	public: virtual void vehCarAudio::SetNon3DParams(void)
 		0x4DC300	public: virtual void vehCarAudio::Set3DParams(void)
 		0x4DC320	public: virtual void vehCarAudio::Update(void)
 		0x4DC340	public: bool vehCarAudio::IsAirBorne(void)
 		0x4DC350	public: void vehCarAudio::EchoOn(void)
 		0x4DC400	public: void vehCarAudio::EchoOff(void)
 		0x4DC450	public: void vehCarAudio::Set2DPan(float)
 		0x4DC4C0	public: void vehCarAudio::UpdateEcho(void)
 		0x4DC4F0	public: bool vehCarAudio::IsBrakeing(void)
 		0x4DC500	public: float vehCarAudio::GetSpeed(void)
 		0x4DC510	private: bool vehCarAudio::LoadImpacts(char *,char *)
 		0x4DC730	public: class AudImpact * vehCarAudio::GetAudImpactPtr(void)
 		0x4DC740	public: static void vehCarAudio::InitStatics(void)
 		0x4DC750	public: static void vehCarAudio::DeallocateStatics(void)
 		0x4DC930	public: vehSemiCarAudio::vehSemiCarAudio(class vehCarSim *,class vehCarDamage *,char *,bool,bool)
 		0x4DC9C0	public: virtual vehSemiCarAudio::~vehSemiCarAudio(void)
 		0x4DC9D0	public: void vehSemiCarAudio::Init(class vehCarSim *,class vehCarDamage *,char *,bool,bool,bool)
 		0x4DCA40	public: virtual void vehSemiCarAudio::UpdateAudio(void)
 		0x4DCA90	public: void vehSemiCarAudio::UpdateAudio3D(void)
 		0x4DCB50	public: void vehSemiCarAudio::UpdateAudioNon3D(void)
 		0x4DCB70	public: void vehSemiCarAudio::UpdateReverse(void)
 		0x4DCBD0	public: void vehSemiCarAudio::UpdateAirBlow(void)
 		0x4DCC40	public: void vehSemiCarAudio::Reset(void)
 		0x4DCC50	public: virtual void vehSemiCarAudio::AssignSounds(void)
 		0x4DCCF0	public: virtual void vehSemiCarAudio::UnAssignSounds(int)
 		0x4DCD70	public: void vehSemiCarAudio::Load(char *)
 		0x4DCE80	public: void vehSemiCarAudio::RemoveFromManager(void)
 		0x4DCE90	public: virtual void vehSemiCarAudio::SetNon3DParams(void)
 		0x4DCF30	public: virtual void vehSemiCarAudio::Set3DParams(void)
 		0x4DCF40	public: virtual void vehSemiCarAudio::Update(void)
 		0x4DCF50	public: void vehSemiCarAudio::EchoOn(void)
 		0x4DCFD0	public: void vehSemiCarAudio::EchoOff(void)
 		0x4DD000	public: void vehSemiCarAudio::Set2DPan(float)
 		0x4DD050	public: void vehSemiCarAudio::UpdateEcho(void)
 		0x4DD1A0	public: vehNitroCarAudio::vehNitroCarAudio(class vehCarSim *,class vehCarDamage *,char *,bool,bool)
 		0x4DD230	public: virtual vehNitroCarAudio::~vehNitroCarAudio(void)
 		0x4DD240	public: void vehNitroCarAudio::Init(class vehCarSim *,class vehCarDamage *,char *,bool,bool,bool)
 		0x4DD2A0	public: virtual void vehNitroCarAudio::UpdateAudio(void)
 		0x4DD2F0	public: void vehNitroCarAudio::UpdateAudio3D(void)
 		0x4DD370	public: void vehNitroCarAudio::UpdateAudioNon3D(void)
 		0x4DD380	public: void vehNitroCarAudio::Reset(void)
 		0x4DD390	public: virtual void vehNitroCarAudio::AssignSounds(void)
 		0x4DD400	public: virtual void vehNitroCarAudio::UnAssignSounds(int)
 		0x4DD450	public: void vehNitroCarAudio::Load(char *)
 		0x4DD550	public: void vehNitroCarAudio::RemoveFromManager(void)
 		0x4DD560	public: virtual void vehNitroCarAudio::SetNon3DParams(void)
 		0x4DD5D0	public: virtual void vehNitroCarAudio::Set3DParams(void)
 		0x4DD5E0	public: virtual void vehNitroCarAudio::Update(void)
 		0x4DD5F0	public: void vehNitroCarAudio::EchoOn(void)
 		0x4DD650	public: void vehNitroCarAudio::EchoOff(void)
 		0x4DD670	public: void vehNitroCarAudio::Set2DPan(float)
 		0x4DD6B0	public: void vehNitroCarAudio::UpdateEcho(void)
 		0x4DD6D0	public: void vehNitroCarAudio::PlayNitro(void)
 		0x4DD760	public: void vehNitroCarAudio::StopNitro(void)
 		0x4DD8B0	public: vehEngineAudio::vehEngineAudio(void)
 		0x4DD8C0	public: virtual vehEngineAudio::~vehEngineAudio(void)
 		0x4DD930	public: int vehEngineAudio::GetSoundIndex(int)
 		0x4DD950	public: void vehEngineAudio::Stop(void)
 		0x4DD980	public: void vehEngineAudio::UpdateRPM(float,float,float,float)
 		0x4DD9C0	public: void vehEngineAudio::UpdateRPM(float)
 		0x4DD9F0	public: void vehEngineAudio::EchoOn(float)
 		0x4DDA20	public: void vehEngineAudio::EchoOff(void)
 		0x4DDA50	public: void vehEngineAudio::Enable3DMode(class Vector3 *)
 		0x4DDA60	public: void vehEngineAudio::Disable3DMode(void)
 		0x4DDA70	public: void vehEngineAudio::AssignSounds(int)
 		0x4DDAC0	public: void vehEngineAudio::UnAssignSounds(void)
 		0x4DDAF0	public: int vehEngineAudio::Load(class Stream *)
 		0x4DDCD0	public: void vehEngineAudio::Silence(int)
 		0x4DDD00	public: void vehEngineAudio::SetPan(float)
 		0x4DDE50	public: vehSurfaceAudio::vehSurfaceAudio(void)
 		0x4DDEF0	public: virtual vehSurfaceAudio::~vehSurfaceAudio(void)
 		0x4DDF50	public: void vehSurfaceAudio::SetDamagePtr(class vehCarDamage *)
 		0x4DDF60	public: void vehSurfaceAudio::SetWheelPointers(class vehWheel *,class vehWheel *,class vehWheel *,class vehWheel *)
 		0x4DDFA0	public: bool vehSurfaceAudio::IsBrakeing(void)
 		0x4DDFD0	public: void vehSurfaceAudio::Update(class vehCarSim *,float,float)
 		0x4DE030	public: void vehSurfaceAudio::Update(class vehCarSim *)
 		0x4DE080	public: void vehSurfaceAudio::UpdateSurface(float)
 		0x4DE1A0	public: void vehSurfaceAudio::UpdateSurface(float,float,float)
 		0x4DE2C0	public: void vehSurfaceAudio::UpdateSkid(float)
 		0x4DE3F0	public: void vehSurfaceAudio::UpdateSkid(float,float,float)
 		0x4DE530	public: int vehSurfaceAudio::SurfaceChanged(void)
 		0x4DE560	public: bool vehSurfaceAudio::LoadCSV(char *,char *)
 		0x4DE730	public: int vehSurfaceAudio::LoadSuspension(char *,char *)
 		0x4DE8C0	public: void vehSurfaceAudio::EchoOn(float)
 		0x4DE8F0	public: void vehSurfaceAudio::EchoOff(void)
 		0x4DE920	public: void vehSurfaceAudio::SetPan(float)
 		0x4DE960	public: void vehSurfaceAudio::StopSkid(void)
 		0x4DE970	public: void vehSurfaceAudio::StopSurface(void)
 		0x4DE980	public: void vehSurfaceAudio::AssignSounds(int)
 		0x4DE9F0	public: void vehSurfaceAudio::UnAssignSounds(void)
 		0x4DEA30	public: void vehSurfaceAudio::UpdateSuspension(void)
 		0x4DEB10	public: void vehSurfaceAudio::UpdateSuspension(float,float)
 		0x4DEC10	public: int vehSurfaceAudio::LoadTireWobble(char *,char *)
 		0x4DED90	public: void vehSurfaceAudio::UpdateTireWobble(class vehCarSim *)
 		0x4DF020	public: void vehSurfaceAudio::UpdateTireWobble(class vehCarSim *,float,float)
 		0x4DF170	public: void vehSurfaceAudio::UpdateEcho(void)
 		0x4DF180	public: void vehSurfaceAudio::UpdateAir(void)
 		0x4DF250	public: void vehSurfaceAudio::SetPositionPtr(class Vector3 *)
 		0x4DF260	public: vehHornAudioTiming::vehHornAudioTiming(void)
 		0x4DF280	public: vehHornAudioTiming::vehHornAudioTiming(class vehHornAudioTiming *)
 		0x4DF2E0	public: vehHornAudioTiming::~vehHornAudioTiming(void)
 		0x4DF330	public: void vehHornAudioTiming::Reset(void)
 		0x4DF340	public: void vehHornAudioTiming::AllocPlayPause(float,float)
 		0x4DF3D0	public: void vehHornAudioTiming::Stop(class AudSoundBase *)
 		0x4DF400	public: void vehHornAudioTiming::Play(class AudSoundBase *)
 		0x4DF440	public: void vehHornAudioTiming::Update(class AudSoundBase *)
 		0x4DF550	public: vehEngineSampleWrapper::vehEngineSampleWrapper(void)
 		0x4DF570	public: virtual vehEngineSampleWrapper::~vehEngineSampleWrapper(void)
 		0x4DF580	public: void vehEngineSampleWrapper::SetSoundPtr(class AudSoundBase *)
 		0x4DF5B0	public: void vehEngineSampleWrapper::DeallocateSoundPtr(void)
 		0x4DF5D0	public: void vehEngineSampleWrapper::Stop(void)
 		0x4DF5F0	public: void vehEngineSampleWrapper::SetPan(float)
 		0x4DF610	public: void vehEngineSampleWrapper::UpdateRPM(float,float,float,float)
 		0x4DF6E0	public: void vehEngineSampleWrapper::UpdateRPM(float)
 		0x4DF790	public: float vehEngineSampleWrapper::CalculateVolumeOld(float)
 		0x4DF7F0	public: float vehEngineSampleWrapper::CalculateVolume(float)
 		0x4DF860	public: float vehEngineSampleWrapper::CalculatePitch(float)
 		0x4DF8A0	public: void vehEngineSampleWrapper::EchoOn(float)
 		0x4DF8D0	public: void vehEngineSampleWrapper::EchoOff(void)
 		0x4DF8F0	public: void vehEngineSampleWrapper::Silence(int)
 		0x4DF920	public: void vehEngineSampleWrapper::ParseCSVBufferOld(char *)
 		0x4DFA40	public: void vehEngineSampleWrapper::ParseCSVBuffer(char *)
 		0x4DFC10	public: void vehEngineSampleWrapper::SetMaxVolume(float)
 		0x4DFD50	public: vehSurfaceAudioData::vehSurfaceAudioData(void)
 		0x4DFD80	public: virtual vehSurfaceAudioData::~vehSurfaceAudioData(void)
 		0x4DFDA0	public: void vehSurfaceAudioData::AllocateSkidSamples(int)
 		0x4DFDD0	public: void vehSurfaceAudioData::StopSkid(void)
 		0x4DFE10	public: void vehSurfaceAudioData::UpdateSkid(float,float,float)
 		0x4E0010	public: void vehSurfaceAudioData::UpdateSkid(float)
 		0x4E00C0	public: void vehSurfaceAudioData::UpdateSurface(float,float,float)
 		0x4E0160	public: void vehSurfaceAudioData::UpdateSurface(float)
 		0x4E01E0	public: void vehSurfaceAudioData::StopSurface(void)
 		0x4E0200	public: bool vehSurfaceAudioData::ParseCSVBuffer(class Stream *)
 		0x4E04E0	public: int vehSurfaceAudioData::SkidPlaying(void)
 		0x4E0520	public: int vehSurfaceAudioData::SurfacePlaying(void)
 		0x4E0540	public: class AudSoundBase * vehSurfaceAudioData::GetSurfaceSoundPtr(void)
 		0x4E0550	public: void vehSurfaceAudioData::AssignSounds(int)
 		0x4E05B0	public: void vehSurfaceAudioData::UnAssignSounds(void)
 		0x4E05E0	public: void vehSurfaceAudioData::SetPan(float)
 		0x4E0640	public: void vehSurfaceAudioData::EchoOn(float)
 		0x4E06C0	public: void vehSurfaceAudioData::EchoOff(void)
 		0x4E0770	public: UIMenu::UIMenu(int)
 		0x4E0870	public: virtual UIMenu::~UIMenu(void)
 		0x4E0930	public: void UIMenu::AssignName(struct LocString *)
 		0x4E0980	public: void UIMenu::AssignBackground(char *)
 		0x4E09D0	public: void UIMenu::Enable(void)
 		0x4E0A40	public: void UIMenu::Disable(void)
 		0x4E0A60	public: virtual void UIMenu::PreSetup(void)
 		0x4E0A70	public: virtual void UIMenu::PostSetup(void)
 		0x4E0A80	public: virtual void UIMenu::Update(void)
 		0x4E0A90	public: void UIMenu::SetAction(enum UIMenu::eSource)
 		0x4E0AB0	public: void UIMenu::ForceWidgetAction(int)
 		0x4E0AD0	public: void UIMenu::ClearAction(void)
 		0x4E0AE0	public: void UIMenu::ClearToolTip(void)
 		0x4E0B10	public: virtual void UIMenu::BackUp(void)
 		0x4E0B20	public: void UIMenu::SetBstate(int)
 		0x4E0B50	public: void UIMenu::SetFocusWidget(int)
 		0x4E0B90	public: int UIMenu::GetWidgetID(void)
 		0x4E0BA0	public: int UIMenu::GetBstate(void)
 		0x4E0BB0	public: void UIMenu::GetDimensions(float &,float &,float &,float &)
 		0x4E0BE0	public: void UIMenu::DisableIME(void)
 		0x4E0C00	public: int UIMenu::FindTheFirstFocusWidget(void)
 		0x4E0C40	public: int UIMenu::Increment(void)
 		0x4E0CF0	public: int UIMenu::Decrement(void)
 		0x4E0DA0	public: int UIMenu::ScanInput(union eqEvent *)
 		0x4E0DE0	public: virtual void UIMenu::CheckInput(void)
 		0x4E0E70	public: void UIMenu::ScaleWidget(float &,float &,float &,float &)
 		0x4E0EB0	public: class uiWidget * UIMenu::AddHotSpot(int,char *,float,float,float,float,class datCallback)
 		0x4E0F90	public: class UITextDropdown * UIMenu::AddTextDropdown(int,struct LocString *,int *,float,float,float,float,class string,int,int,int,class datCallback,char *,class datCallback)
 		0x4E1120	public: class UITextRoller * UIMenu::AddTextRoller(int,struct LocString *,int *,float,float,float,float,class string,int,int,int,int,class datCallback)
 		0x4E1270	public: class UITextRoller2 * UIMenu::AddTextRoller2(int,struct LocString *,int *,float,float,float,float,class string,int,int,int,int,class datCallback)
 		0x4E13E0	public: class UITextScroll * UIMenu::AddTextScroll(int,void *,float,float,float,float,class string,int,int *,class datCallback)
 		0x4E1580	public: class UICompositeScroll * UIMenu::AddCompScroll(int,float,float,float,float,float,int,int *,int,int,class datCallback)
 		0x4E1700	public: class UITextField * UIMenu::AddTextField(int,struct LocString *,char *,float,float,float,float,int,int,int,int,int,class datCallback)
 		0x4E1860	public: class UIControlWidget * UIMenu::AddUIControl(int,float,float,float,float,float,class mmIO *,class datCallback)
 		0x4E1940	public: class UISlider * UIMenu::AddSlider(int,struct LocString *,float *,float,float,float,float,float,float,int,int,int,int,class datCallback,class datCallback)
 		0x4E1A90	public: class UIButton * UIMenu::AddButton(int,struct LocString *,float,float,float,float,int,int,class datCallback,int)
 		0x4E1BB0	public: class UILabel * UIMenu::AddLabel(int,struct LocString *,float,float,float,float,int,int)
 		0x4E1CB0	public: class UIBMLabel * UIMenu::AddBMLabel(int,char *,class string *,float,float,int *)
 		0x4E1DC0	public: class UIIcon * UIMenu::AddIcon(int,char *,float,float)
 		0x4E1ED0	public: class UIIconW * UIMenu::AddIconW(int,struct LocString *,char *,float,float,float,float,class datCallback)
 		0x4E1FE0	public: class UIToggleButton * UIMenu::AddToggle(int,struct LocString *,int *,float,float,float,float,int,int,class datCallback)
 		0x4E2100	public: class UIToggleButton2 * UIMenu::AddToggle2(int,struct LocString *,int *,float,float,float,float,int,int,class datCallback)
 		0x4E2220	public: class UIMexButton * UIMenu::AddMex(int,struct LocString *,int *,int,float,float,float,float,int,int,class datCallback)
 		0x4E2340	public: class UIBMButton * UIMenu::AddBMButton(int,char *,float,float,int,class datCallback,int *,int,int,class datCallback)
 		0x4E24D0	public: class UICWArray * UIMenu::AddCWArray(int,float,float,float,float,int,class datCallback)
 		0x4E2610	public: class UIVScrollBar * UIMenu::AddVScrollBar(int,int *,float,float,float,float,float,float,int,int,class datCallback)
 		0x4E2760	public: void UIMenu::MouseAction(union eqEvent)
 		0x4E27D0	public: void UIMenu::KeyboardAction(union eqEvent)
 		0x4E2860	public: class uiWidget * UIMenu::MouseHitCheck(int,float,float)
 		0x4E2960	public: void UIMenu::SetSelected(void)
 		0x4E2990	public: void UIMenu::ClearSelected(void)
 		0x4E29C0	public: void UIMenu::ClearWidgets(void)
 		0x4E29F0	public: void UIMenu::CheckMouseHits(void)
 		0x4E2B40	public: void UIMenu::AddWidget(class uiWidget *,char *,float,float,float,float,int,char *)
 		0x4E2D40	public: virtual void * UIMenu::`scalar deleting destructor'(unsigned int)
 		0x4E2D70	public: virtual int UIMenu::IsAnOptionMenu(void)
 		0x4E2D80	public: string::string(class string const &)
 		0x4E2DF0	public: MenuManager::MenuManager(void)
 		0x4E3490	public: virtual MenuManager::~MenuManager(void)
 		0x4E36F0	public: void MenuManager::GetScale(float &,float &,float &,float &)
 		0x4E3760	public: class uiWidget * MenuManager::MouseAction(int,float,float)
 		0x4E37E0	public: void MenuManager::ClearAllWidgets(void)
 		0x4E3820	public: void MenuManager::Init(int,int,char *)
 		0x4E3B10	public: void MenuManager::Init(class asCamera *,int,int,float,float,float,float)
 		0x4E3D30	public: void MenuManager::InitCommonStuff(int,int)
 		0x4E4030	public: void MenuManager::AddPointer(void)
 		0x4E4040	public: void MenuManager::InitGlobalStrings(void)
 		0x4E48A0	public: void MenuManager::LoadRaceNames(void)
 		0x4E4C30	public: char * MenuManager::GetControllerName(int)
 		0x4E4CD0	public: void * MenuManager::GetFont(int)
 		0x4E4DA0	public: class Vector4 & MenuManager::GetFGColor(int)
 		0x4E4F20	public: void MenuManager::CheckBG(class UIMenu *)
 		0x4E4F40	public: void MenuManager::SetDefaultBackgroundImage(char *)
 		0x4E4FA0	public: void MenuManager::SetBackgroundImage(char *)
 		0x4E4FF0	public: void MenuManager::TogglePU(void)
 		0x4E5010	public: void MenuManager::EnablePU(void)
 		0x4E5080	public: void MenuManager::AdjustPopupCard(class UIMenu *)
 		0x4E50D0	public: void MenuManager::DisablePU(void)
 		0x4E5110	public: void MenuManager::OpenDialog(int)
 		0x4E5190	public: void MenuManager::CloseDialog(void)
 		0x4E51C0	public: void MenuManager::Enable(int)
 		0x4E5230	public: void MenuManager::Disable(int)
 		0x4E5270	public: void MenuManager::EnableNavBar(void)
 		0x4E5290	public: void MenuManager::DisableNavBar(void)
 		0x4E52A0	public: void MenuManager::Kill(void)
 		0x4E5320	public: void MenuManager::PlaySound(int)
 		0x4E53D0	public: void MenuManager::DeclareLastDrawn(class asNode *)
 		0x4E53E0	public: virtual void MenuManager::ResChange(int,int)
 		0x4E5410	public: virtual void MenuManager::Update(void)
 		0x4E5440	public: void MenuManager::Flush(void)
 		0x4E5470	public: void MenuManager::CheckInput(void)
 		0x4E54F0	public: void MenuManager::ToggleFocus(int)
 		0x4E5570	public: void MenuManager::RegisterWidgetFocus(int,float,float,float,float,class uiWidget *)
 		0x4E55D0	public: int MenuManager::ScanGlobalKeys(int)
 		0x4E5840	public: void MenuManager::SwitchFocus(class UIMenu *)
 		0x4E5890	public: void MenuManager::NotifyMouseSelect(class UIMenu *)
 		0x4E58D0	public: class UIMenu * MenuManager::GetCurrentMenu(void)
 		0x4E5900	public: int MenuManager::FindMenu(int)
 		0x4E5940	public: int MenuManager::CurrentMenuSelected(void)
 		0x4E5960	public: int MenuManager::MenuState(int)
 		0x4E59B0	public: int MenuManager::ActionID(int)
 		0x4E59F0	public: void MenuManager::ForceCurrentFocus(void)
 		0x4E5A20	public: void MenuManager::SetFocus(class UIMenu *)
 		0x4E5A30	public: int MenuManager::Switch(int)
 		0x4E5AD0	public: void MenuManager::SetPreviousMenu(int)
 		0x4E5B00	public: int MenuManager::GetPreviousMenu(void)
 		0x4E5B20	public: int MenuManager::AddMenu2(class UIMenu *)
 		0x4E5B80	public: void MenuManager::DeleteMenu(class UIMenu *)
 		0x4E5BE0	private: void MenuManager::PlayMenuSwitchSound(void)
 		0x4E5C90	public: void MenuManager::AllocateMenuSwitchAudio(void)
 		0x4E5E30	public: void MenuManager::PlayRecordsSound(void)
 		0x4E5E60	public: void MenuManager::PlayReplaySound(void)
 		0x4E5E90	public: void MenuManager::AddBrackets(class UIIcon *,class UIIcon *,class uiWidget *,float,float)
 		0x4E5F70	public: void MenuManager::Help(void)
 		0x4E5FE0	unsigned long __stdcall HelpWatcher(void *)
 		0x4E6200	public: virtual void * MenuManager::`scalar deleting destructor'(unsigned int)
 		0x4E6230	public: uiNavBar::uiNavBar(int)
 		0x4E6460	public: void uiNavBar::Help(void)
 		0x4E6470	public: void uiNavBar::Minimize(void)
 		0x4E64A0	public: virtual uiNavBar::~uiNavBar(void)
 		0x4E64B0	public: void uiNavBar::ResetState(void)
 		0x4E64C0	public: void uiNavBar::OptionActive(void)
 		0x4E64E0	public: void uiNavBar::OptionInActive(void)
 		0x4E6500	public: virtual void uiNavBar::Update(void)
 		0x4E65A0	public: void uiNavBar::SetPrevPos(float,float)
 		0x4E65F0	public: void uiNavBar::TurnOnPrev(void)
 		0x4E6610	public: void uiNavBar::TurnOffPrev(void)
 		0x4E6630	public: void uiNavBar::SetPrevBitmap(char *)
 		0x4E6650	public: virtual void * uiNavBar::`scalar deleting destructor'(unsigned int)
 		0x4E6680	public: virtual void uiNavBar::BackUp(void)
 		0x4E6690	public: UITextField::UITextField(void)
 		0x4E67B0	public: virtual UITextField::~UITextField(void)
 		0x4E6820	public: void UITextField::Init(struct LocString *,char *,float,float,float,float,int,int,int,int,int,class datCallback,class UIMenu *)
 		0x4E6B20	public: void UITextField::SetText(struct LocString *)
 		0x4E6B40	public: void UITextField::SetField(char *)
 		0x4E6BA0	public: virtual void UITextField::CaptureAction(union eqEvent)
 		0x4E6BB0	public: virtual void UITextField::Action(union eqEvent)
 		0x4E6C00	public: void UITextField::ClearField(void)
 		0x4E6C60	public: void UITextField::SetTextField(void)
 		0x4E6CB0	public: void UITextField::ToggleField(int)
 		0x4E6E00	public: virtual void UITextField::Switch(int)
 		0x4E6EB0	public: int UITextField::IsValidChar(unsigned short)
 		0x4E6F70	public: void UITextField::WmCharHandler(unsigned char)
 		0x4E70F0	public: void UITextField::KeyAction(union eqEvent *)
 		0x4E7200	public: void UITextField::SetCompositionWindow(void)
 		0x4E72F0	public: virtual void * UITextField::`scalar deleting destructor'(unsigned int)
 		0x4E7320	public: virtual uiWidget::~uiWidget(void)
 		0x4E7330	public: virtual void uiWidget::Disable(void)
 		0x4E7340	public: virtual void uiWidget::Enable(void)
 		0x4E7350	public: virtual void uiWidget::TurnOn(void)
 		0x4E7370	public: virtual void uiWidget::TurnOff(void)
 		0x4E7380	public: virtual void uiWidget::SetReadOnly(int)
 		0x4E73A0	public: virtual void uiWidget::Action(union eqEvent)
 		0x4E73B0	public: virtual void uiWidget::CaptureAction(union eqEvent)
 		0x4E73C0	public: virtual void uiWidget::EvalMouseX(float)
 		0x4E73D0	public: virtual char * uiWidget::ReturnDescription(void)
 		0x4E73E0	public: virtual void uiWidget::SetPosition(float,float)
 		0x4E73F0	public: virtual float uiWidget::GetScreenHeight(void)
 		0x4E7400	public: virtual void * uiWidget::`scalar deleting destructor'(unsigned int)
 		0x4E7430	public: virtual void UITextField::Update(void)
 		0x4E7440	public: uiWidget::uiWidget(void)
 		0x4E7470	public: void uiWidget::AddToolTip(class UIMenu *,struct LocString *)
 		0x4E7480	public: virtual void uiWidget::Switch(int)
 		0x4E74A0	public: void uiWidget::ResetToolTip(void)
 		0x4E74B0	public: void uiWidget::SetToolTipText(struct LocString *)
 		0x4E74D0	public: WArray::WArray(void)
 		0x4E74E0	public: WArray::~WArray(void)
 		0x4E74F0	public: void WArray::Init(int)
 		0x4E7530	public: void WArray::Write(char *)
 		0x4E75F0	public: void WArray::DumpMenu(class Stream *,class UIMenu *)
 		0x4E7830	public: void WArray::Flush(void)
 		0x4E7840	public: void WArray::Read(char *)
 		0x4E7A00	public: void WArray::AddWidgetData(int,int,class Vector4 &,char *)
 		0x4E7A60	public: int WArray::RetrieveWidgetData(int,int,float &,float &,float &,float &)
 		0x4E7C80	public: UITextDropdown::UITextDropdown(void)
 		0x4E7D20	public: virtual UITextDropdown::~UITextDropdown(void)
 		0x4E7DB0	public: void UITextDropdown::Init(struct LocString *,int *,float,float,float,float,class string,int,int,int,class datCallback,char *,class datCallback)
 		0x4E8180	public: virtual float UITextDropdown::GetScreenHeight(void)
 		0x4E8190	public: void UITextDropdown::SetPos(float,float)
 		0x4E81A0	public: void UITextDropdown::AssignString(class string)
 		0x4E8250	public: void UITextDropdown::SetData(int *)
 		0x4E8280	public: virtual void UITextDropdown::Update(void)
 		0x4E82F0	public: void UITextDropdown::SetText(struct LocString *)
 		0x4E8300	public: virtual void UITextDropdown::CaptureAction(union eqEvent)
 		0x4E8570	int inRange(float,float,float)
 		0x4E85D0	public: virtual void UITextDropdown::Action(union eqEvent)
 		0x4E8680	public: virtual void UITextDropdown::Switch(int)
 		0x4E8710	public: void UITextDropdown::SetSliderFocus(int)
 		0x4E87C0	public: int UITextDropdown::GetValue(void)
 		0x4E87D0	public: int UITextDropdown::SetValue(int)
 		0x4E8800	public: void UITextDropdown::SetDisabledMask(long)
 		0x4E8820	public: int UITextDropdown::AnyEnabled(void)
 		0x4E8830	public: virtual void UITextDropdown::Cull(void)
 		0x4E8890	public: virtual void * UITextDropdown::`scalar deleting destructor'(unsigned int)
 		0x4E88C0	public: static int gfxPipeline::GetWidth(void)
 		0x4E88D0	public: UITextRoller::UITextRoller(void)
 		0x4E89A0	public: virtual UITextRoller::~UITextRoller(void)
 		0x4E8A10	public: void UITextRoller::Init(struct LocString *,int *,float,float,float,float,class string,int,int,int,int,class datCallback,class UIMenu *)
 		0x4E8EA0	public: virtual void UITextRoller::Update(void)
 		0x4E8F00	public: virtual void UITextRoller::Switch(int)
 		0x4E8F30	public: virtual void UITextRoller::Action(union eqEvent)
 		0x4E9020	public: void UITextRoller::EvalMouseXY(float,float)
 		0x4E9100	public: int UITextRoller::SetValue(int)
 		0x4E91A0	public: void UITextRoller::SetString(class string)
 		0x4E9270	public: void UITextRoller::SetText(void)
 		0x4E92E0	public: int UITextRoller::Inc(void)
 		0x4E9300	public: int UITextRoller::Dec(void)
 		0x4E9320	public: virtual void UITextRoller::Cull(void)
 		0x4E93C0	public: virtual void * UITextRoller::`scalar deleting destructor'(unsigned int)
 		0x4E93F0	public: UITextRoller2::UITextRoller2(void)
 		0x4E94A0	public: virtual UITextRoller2::~UITextRoller2(void)
 		0x4E9510	public: void UITextRoller2::Init(struct LocString *,int *,float,float,float,float,class string,int,int,int,int,class datCallback,class UIMenu *)
 		0x4E9BA0	public: virtual void UITextRoller2::Update(void)
 		0x4E9C00	public: virtual void UITextRoller2::Switch(int)
 		0x4E9CA0	public: virtual void UITextRoller2::Action(union eqEvent)
 		0x4E9D90	public: void UITextRoller2::EvalMouseXY(float,float)
 		0x4E9E60	public: int UITextRoller2::SetValue(int)
 		0x4E9F10	public: void UITextRoller2::SetString(class string)
 		0x4E9FE0	public: void UITextRoller2::SetData(int *)
 		0x4EA000	public: void UITextRoller2::SetText(void)
 		0x4EA070	public: int UITextRoller2::Inc(void)
 		0x4EA0A0	public: int UITextRoller2::Dec(void)
 		0x4EA0D0	public: virtual void UITextRoller2::Cull(void)
 		0x4EA1B0	public: virtual void * UITextRoller2::`scalar deleting destructor'(unsigned int)
 		0x4EA1E0	public: UITextScroll::UITextScroll(void)
 		0x4EA2F0	public: virtual UITextScroll::~UITextScroll(void)
 		0x4EA3D0	public: void UITextScroll::Init(void *,float,float,float,float,class string,int,int *,class datCallback)
 		0x4EA730	public: void UITextScroll::InitVScroll(float,float,float)
 		0x4EA740	public: void UITextScroll::VScrollCB(void)
 		0x4EA780	public: void UITextScroll::SetVScrollVals(void)
 		0x4EA7A0	public: void UITextScroll::SetVScrollPos(void)
 		0x4EA7D0	public: void UITextScroll::Recalc(class string)
 		0x4EA950	private: void UITextScroll::FillScroll(void)
 		0x4EAA30	public: void UITextScroll::GetCurrentString(char *,int)
 		0x4EAA80	public: void UITextScroll::SetHighlight(int)
 		0x4EAAD0	public: int UITextScroll::GetHit(float,float)
 		0x4EAB50	private: void UITextScroll::KeyAction(void)
 		0x4EABB0	public: virtual void UITextScroll::Action(union eqEvent)
 		0x4EAC70	public: virtual void UITextScroll::Switch(int)
 		0x4EACB0	private: void UITextScroll::SetTextColor(void)
 		0x4EAD10	public: void UITextScroll::SetText(int,struct LocString *)
 		0x4EAD50	private: void UITextScroll::ResetTextScroll(void)
 		0x4EADD0	private: void UITextScroll::InitTextScroll(class string)
 		0x4EAF00	private: void UITextScroll::AddTextScrollLine(char *,int)
 		0x4EAF80	private: void UITextScroll::AddTextScrollLine(char *)
 		0x4EB020	public: virtual void * UITextScroll::`scalar deleting destructor'(unsigned int)
 		0x4EB050	public: UICompositeScroll::UICompositeScroll(void)
 		0x4EB140	public: virtual UICompositeScroll::~UICompositeScroll(void)
 		0x4EB1E0	public: void UICompositeScroll::Init(float,float,float,float,float,int,int *,int,int,class datCallback)
 		0x4EB410	public: void UICompositeScroll::InitVScroll(float,float,float)
 		0x4EB490	public: void UICompositeScroll::RemoveAllComponentChildren(void)
 		0x4EB4F0	public: void UICompositeScroll::AddComponent(class mmCompBase *)
 		0x4EB5C0	public: void UICompositeScroll::AddTitle(class mmCompBase *)
 		0x4EB5E0	public: int UICompositeScroll::GetSelectedCount(void)
 		0x4EB630	public: void UICompositeScroll::Redraw(void)
 		0x4EB760	public: void UICompositeScroll::VScrollCB(void)
 		0x4EB7D0	public: void UICompositeScroll::SetVScrollVals(void)
 		0x4EB820	public: void UICompositeScroll::SetVScrollPos(void)
 		0x4EB850	public: virtual void UICompositeScroll::Reset(void)
 		0x4EB870	public: virtual void UICompositeScroll::Update(void)
 		0x4EB880	public: int UICompositeScroll::GetHit(float,float)
 		0x4EB900	public: virtual void UICompositeScroll::Action(union eqEvent)
 		0x4EBD10	public: virtual void UICompositeScroll::CaptureAction(union eqEvent)
 		0x4EBD80	public: virtual void UICompositeScroll::Switch(int)
 		0x4EBDC0	public: void UICompositeScroll::Clear(void)
 		0x4EBDD0	public: void UICompositeScroll::SetHighlight(int)
 		0x4EBDF0	public: void UICompositeScroll::SetHighlightComp(void)
 		0x4EBE90	public: float UICompositeScroll::GetHeight(void)
 		0x4EBEB0	public: void UICompositeScroll::SetPosition(int)
 		0x4EBEF0	public: virtual void * UICompositeScroll::`scalar deleting destructor'(unsigned int)
 		0x4EBF20	public: UIControlWidget::UIControlWidget(void)
 		0x4EC030	public: virtual UIControlWidget::~UIControlWidget(void)
 		0x4EC0D0	public: void UIControlWidget::Init(float,float,float,float,float,class mmIO *,class datCallback)
 		0x4EC250	public: void UIControlWidget::SetPosition(float,float,float,float)
 		0x4EC310	public: virtual void UIControlWidget::Update(void)
 		0x4EC330	public: void UIControlWidget::UpdateField(void)
 		0x4EC360	public: virtual void UIControlWidget::Action(union eqEvent)
 		0x4EC3B0	public: virtual void UIControlWidget::Switch(int)
 		0x4EC420	public: void UIControlWidget::EnableField(void)
 		0x4EC480	public: void UIControlWidget::DisableField(void)
 		0x4EC4D0	public: virtual void * UIControlWidget::`scalar deleting destructor'(unsigned int)
 		0x4EC500	public: virtual void UIControlWidget::TurnOn(void)
 		0x4EC510	public: virtual void UIControlWidget::TurnOff(void)
 		0x4EC520	public: UISlider::UISlider(void)
 		0x4EC5C0	public: virtual UISlider::~UISlider(void)
 		0x4EC630	public: void UISlider::Init(struct LocString *,float *,float,float,float,float,float,float,int,int,int,int,class datCallback,class UIMenu *,class datCallback)
 		0x4EC860	public: virtual void UISlider::SetPosition(float,float)
 		0x4EC990	public: void UISlider::SetText(struct LocString *)
 		0x4EC9A0	public: virtual void UISlider::Update(void)
 		0x4ECA00	public: virtual void UISlider::Action(union eqEvent)
 		0x4ECAC0	public: virtual void UISlider::Switch(int)
 		0x4ECB40	public: int UISlider::TestHit(float,float)
 		0x4ECB50	public: void UISlider::SetReadWrite(int)
 		0x4ECB90	public: int UISlider::IsReadWrite(void)
 		0x4ECBA0	public: float UISlider::GetValue(void)
 		0x4ECBB0	public: float UISlider::SetValue(float)
 		0x4ECBE0	public: void UISlider::SetMouseParams(float)
 		0x4ECC30	public: void UISlider::EvalMouseXY(float,float)
 		0x4ECD40	public: void UISlider::SetData(float)
 		0x4ECD60	public: float UISlider::GetFudgeWidth(void)
 		0x4ECD70	public: virtual void * UISlider::`scalar deleting destructor'(unsigned int)
 		0x4ECDA0	public: virtual float UISlider::GetScreenHeight(void)
 		0x4ECDB0	public: UIButton::UIButton(void)
 		0x4ECE50	public: virtual UIButton::~UIButton(void)
 		0x4ECEE0	public: void UIButton::Init(struct LocString *,int,float,float,float,float,int,class datCallback)
 		0x4ECFB0	public: virtual void UIButton::Update(void)
 		0x4ECFC0	public: void UIButton::SetString(struct LocString *)
 		0x4ECFE0	private: void UIButton::DrawOff(void)
 		0x4ED010	private: void UIButton::DrawOn(void)
 		0x4ED040	public: virtual void UIButton::Action(union eqEvent)
 		0x4ED090	public: virtual void UIButton::SetReadOnly(int)
 		0x4ED0D0	public: virtual void UIButton::Switch(int)
 		0x4ED140	public: void UIButton::SetType(int)
 		0x4ED190	public: int UIButton::TestHit(float,float)
 		0x4ED1A0	public: virtual void * UIButton::`scalar deleting destructor'(unsigned int)
 		0x4ED1D0	public: virtual void UIButton::Enable(void)
 		0x4ED1F0	public: virtual void UIButton::Disable(void)
 		0x4ED200	public: UILabel::UILabel(void)
 		0x4ED280	public: virtual UILabel::~UILabel(void)
 		0x4ED2E0	public: void UILabel::Init(struct LocString *,int,float,float,float,float,int)
 		0x4ED3A0	public: void UILabel::SetText(struct LocString *)
 		0x4ED3C0	public: virtual void UILabel::Update(void)
 		0x4ED400	public: void UILabel::SetBlink(int)
 		0x4ED430	public: virtual void UILabel::Switch(int)
 		0x4ED440	public: void UILabel::SwitchState(int)
 		0x4ED490	public: virtual void * UILabel::`scalar deleting destructor'(unsigned int)
 		0x4ED4C0	public: virtual void UILabel::Action(union eqEvent)
 		0x4ED4D0	public: UIBMLabel::UIBMLabel(void)
 		0x4ED540	public: virtual UIBMLabel::~UIBMLabel(void)
 		0x4ED5C0	public: void UIBMLabel::Init(class string *,float,float,int *)
 		0x4ED680	public: void UIBMLabel::SetBitmapName(class string *)
 		0x4ED720	private: void UIBMLabel::LoadBitmap(void)
 		0x4ED7F0	public: virtual void UIBMLabel::Update(void)
 		0x4ED820	public: virtual void UIBMLabel::Cull(void)
 		0x4ED850	public: virtual void * UIBMLabel::`scalar deleting destructor'(unsigned int)
 		0x4ED880	public: UIIcon::UIIcon(void)
 		0x4ED8D0	public: virtual UIIcon::~UIIcon(void)
 		0x4ED8E0	public: void UIIcon::Init(char *,float,float)
 		0x4ED920	public: void UIIcon::LoadBitchmap(char *)
 		0x4ED930	public: void UIIcon::LoadBitmap(char *)
 		0x4ED970	public: void UIIcon::GetHitArea(float &,float &)
 		0x4ED9B0	public: virtual void UIIcon::Switch(int)
 		0x4ED9F0	public: virtual void UIIcon::Update(void)
 		0x4EDA10	public: virtual void UIIcon::Cull(void)
 		0x4EDA40	public: virtual void * UIIcon::`scalar deleting destructor'(unsigned int)
 		0x4EDA70	public: UIIconW::UIIconW(void)
 		0x4EDB30	public: virtual UIIconW::~UIIconW(void)
 		0x4EDBA0	public: void UIIconW::Init(struct LocString *,char *,float,float,float,float,class datCallback)
 		0x4EDC90	public: virtual void UIIconW::Action(union eqEvent)
 		0x4EDCF0	public: virtual void UIIconW::Update(void)
 		0x4EDD70	public: virtual void UIIconW::Switch(int)
 		0x4EDDE0	public: virtual void * UIIconW::`scalar deleting destructor'(unsigned int)
 		0x4EDE10	public: UIToggleButton::UIToggleButton(void)
 		0x4EDE90	public: virtual UIToggleButton::~UIToggleButton(void)
 		0x4EDF00	public: void UIToggleButton::Init(struct LocString *,int *,float,float,float,float,int,int,class datCallback)
 		0x4EDFA0	protected: virtual void UIToggleButton::DrawOff(void)
 		0x4EDFC0	protected: virtual void UIToggleButton::DrawOn(void)
 		0x4EDFE0	public: virtual void UIToggleButton::DoToggle(void)
 		0x4EE000	public: virtual void UIToggleButton::Action(union eqEvent)
 		0x4EE080	public: virtual void * UIToggleButton::`scalar deleting destructor'(unsigned int)
 		0x4EE0B0	public: virtual void UIToggleButton::Update(void)
 		0x4EE0C0	public: UIToggleButton2::UIToggleButton2(void)
 		0x4EE140	public: virtual UIToggleButton2::~UIToggleButton2(void)
 		0x4EE150	public: void UIToggleButton2::Init(struct LocString *,int *,float,float,float,float,int,int,class datCallback)
 		0x4EE220	protected: virtual void UIToggleButton2::DrawOff(void)
 		0x4EE260	protected: virtual void UIToggleButton2::DrawOn(void)
 		0x4EE2A0	public: void UIToggleButton2::Unkill(void)
 		0x4EE2D0	public: virtual void UIToggleButton2::DoToggle(void)
 		0x4EE2F0	public: virtual void UIToggleButton2::Action(union eqEvent)
 		0x4EE370	public: virtual void UIToggleButton2::Switch(int)
 		0x4EE3E0	public: virtual void * UIToggleButton2::`scalar deleting destructor'(unsigned int)
 		0x4EE410	public: virtual void UIToggleButton2::Update(void)
 		0x4EE420	public: virtual void UIToggleButton2::Enable(void)
 		0x4EE430	public: virtual void UIToggleButton2::Disable(void)
 		0x4EE440	public: UIMexButton::UIMexButton(void)
 		0x4EE4C0	public: virtual UIMexButton::~UIMexButton(void)
 		0x4EE4D0	public: void UIMexButton::Init(struct LocString *,int *,int,float,float,float,float,int,int,class datCallback)
 		0x4EE590	public: virtual void UIMexButton::Update(void)
 		0x4EE5E0	private: virtual void UIMexButton::DrawOff(void)
 		0x4EE5F0	private: virtual void UIMexButton::DrawOn(void)
 		0x4EE620	public: virtual void UIMexButton::DoToggle(void)
 		0x4EE640	public: virtual void UIMexButton::Action(union eqEvent)
 		0x4EE6C0	public: virtual void * UIMexButton::`scalar deleting destructor'(unsigned int)
 		0x4EE6F0	public: UIBMButton::UIBMButton(void)
 		0x4EE790	public: virtual UIBMButton::~UIBMButton(void)
 		0x4EE810	public: void UIBMButton::Init(char *,float,float,int,int,int *,int,int,struct LocString *,class datCallback,class datCallback)
 		0x4EEA90	public: void UIBMButton::LoadBitmap(char *)
 		0x4EEAD0	public: int UIBMButton::GetDiv(void)
 		0x4EEB00	private: void UIBMButton::GetSize(void)
 		0x4EEB30	public: virtual void UIBMButton::SetPosition(float,float)
 		0x4EEC80	public: void UIBMButton::GetHitArea(float &,float &)
 		0x4EECD0	public: void UIBMButton::DoToggle(void)
 		0x4EED90	public: void UIBMButton::Kill(void)
 		0x4EEDB0	public: void UIBMButton::Unkill(void)
 		0x4EEDF0	public: virtual void UIBMButton::Switch(int)
 		0x4EEF20	public: virtual void UIBMButton::Action(union eqEvent)
 		0x4EEFE0	public: void UIBMButton::MexOff(void)
 		0x4EEFF0	public: void UIBMButton::MexOn(void)
 		0x4EF030	public: void UIBMButton::MexToggle(void)
 		0x4EF060	public: virtual void UIBMButton::Update(void)
 		0x4EF1F0	public: virtual char * UIBMButton::ReturnDescription(void)
 		0x4EF2A0	public: virtual float UIBMButton::GetScreenHeight(void)
 		0x4EF2B0	public: virtual void UIBMButton::Cull(void)
 		0x4EF430	private: static void UIBMButton::AllocateSounds(void)
 		0x4EF620	private: void UIBMButton::PlaySound(void)
 		0x4EF660	public: virtual void * UIBMButton::`scalar deleting destructor'(unsigned int)
 		0x4EF690	public: virtual void UIBMButton::Enable(void)
 		0x4EF6B0	public: virtual void UIBMButton::Disable(void)
 		0x4EF6D0	public: UICWArray::UICWArray(void)
 		0x4EF7A0	public: virtual UICWArray::~UICWArray(void)
 		0x4EF830	public: virtual void UICWArray::Reset(void)
 		0x4EF840	public: void UICWArray::Init(float,float,float,float,int,class datCallback)
 		0x4EFA90	public: void UICWArray::VScrollCB(void)
 		0x4EFB00	public: void UICWArray::SetVScrollVals(void)
 		0x4EFB70	public: void UICWArray::SetVScrollPos(void)
 		0x4EFBA0	public: void UICWArray::SetStartOffset(int)
 		0x4EFBE0	public: void UICWArray::Redraw(void)
 		0x4EFD40	public: virtual void UICWArray::Switch(int)
 		0x4EFD80	public: virtual void UICWArray::Action(union eqEvent)
 		0x4EFEC0	public: virtual void UICWArray::CaptureAction(union eqEvent)
 		0x4EFF30	public: virtual void UICWArray::Update(void)
 		0x4EFFC0	public: void UICWArray::EnterCapture(int)
 		0x4F0030	public: void UICWArray::ForceCapture(void)
 		0x4F0060	public: void UICWArray::AcceptCapture(void)
 		0x4F00B0	public: void UICWArray::ResetCapture(void)
 		0x4F00E0	public: void UICWArray::CheckCapture(void)
 		0x4F0190	public: void UICWArray::SaveCFG(void)
 		0x4F01D0	public: void UICWArray::LoadCFG(void)
 		0x4F0220	public: void UICWArray::DefaultCFG(void)
 		0x4F0250	public: void UICWArray::DebugForceSetting(void)
 		0x4F0270	public: virtual void * UICWArray::`scalar deleting destructor'(unsigned int)
 		0x4F02A0	public: virtual void * UIControlWidget::`vector deleting destructor'(unsigned int)
 		0x4F0300	public: UIVScrollBar::UIVScrollBar(void)
 		0x4F03A0	public: virtual UIVScrollBar::~UIVScrollBar(void)
 		0x4F0430	public: void UIVScrollBar::Init(float,float,float,float,int,float,float,int *,class datCallback,int)
 		0x4F04A0	public: void UIVScrollBar::LoadBitmap(void)
 		0x4F05C0	public: void UIVScrollBar::SetHotSpots(void)
 		0x4F0650	public: float UIVScrollBar::Inc(void)
 		0x4F06B0	public: float UIVScrollBar::Dec(void)
 		0x4F0710	public: void UIVScrollBar::SetStep(int,float)
 		0x4F0770	public: void UIVScrollBar::SetRange(float,float)
 		0x4F07D0	public: void UIVScrollBar::SetTrough(float,float)
 		0x4F0850	public: virtual void UIVScrollBar::Update(void)
 		0x4F0870	public: virtual void UIVScrollBar::Switch(int)
 		0x4F08C0	public: virtual void UIVScrollBar::Action(union eqEvent)
 		0x4F0990	public: void UIVScrollBar::EvalMouseXY(float,float)
 		0x4F0B20	public: virtual void UIVScrollBar::Cull(void)
 		0x4F0C90	public: virtual void * UIVScrollBar::`scalar deleting destructor'(unsigned int)
 		0x4F0CC0	public: virtual void UIVScrollBar::SetPosition(float,float)
 		0x4F0CE0	public: virtual void UIVScrollBar::Enable(void)
 		0x4F0D00	public: virtual void UIVScrollBar::Disable(void)
 		0x4F0D20	public: MArray::MArray(void)
 		0x4F0D30	public: MArray::~MArray(void)
 		0x4F0D40	public: void MArray::Init(int)
 		0x4F0D80	public: void MArray::Write(char *)
 		0x4F0F30	public: void MArray::Flush(void)
 		0x4F0F40	public: void MArray::Read(char *)
 		0x4F10E0	public: void MArray::AddMenuData(int,class Vector4 &,char *)
 		0x4F1130	public: int MArray::RetrieveMenuData(int,float &,float &,float &,float &)
 		0x4F1200	public: sfPointer::sfPointer(void)
 		0x4F1270	public: virtual sfPointer::~sfPointer(void)
 		0x4F12D0	public: void sfPointer::Init(void)
 		0x4F12F0	public: virtual void sfPointer::ResChange(int,int)
 		0x4F1350	public: float sfPointer::GetPointerHeight(void)
 		0x4F1360	public: virtual void sfPointer::Update(void)
 		0x4F1560	private: void sfPointer::UpdateAttached(void)
 		0x4F1570	public: void sfPointer::WaitForRelease(void)
 		0x4F1580	public: virtual void sfPointer::Cull(void)
 		0x4F15F0	public: virtual void * sfPointer::`scalar deleting destructor'(unsigned int)
 		0x4F1620	public: mmToolTip::mmToolTip(void)
 		0x4F1690	public: virtual mmToolTip::~mmToolTip(void)
 		0x4F16F0	public: void mmToolTip::Init(class UIMenu *,struct LocString *)
 		0x4F17A0	public: void mmToolTip::SetText(struct LocString *)
 		0x4F17C0	public: void mmToolTip::Switch(int)
 		0x4F17D0	public: virtual void mmToolTip::Update(void)
 		0x4F17E0	public: virtual void * mmToolTip::`scalar deleting destructor'(unsigned int)
 		0x4F1810	public: TextDropWidget::TextDropWidget(void)
 		0x4F18D0	public: virtual TextDropWidget::~TextDropWidget(void)
 		0x4F1940	public: void TextDropWidget::Init(void *,float,float,float,float,float,class string,int)
 		0x4F1A50	public: int TextDropWidget::GetCount(void)
 		0x4F1A60	public: void TextDropWidget::SetString(class string)
 		0x4F1B20	public: int TextDropWidget::SetValue(int)
 		0x4F1BC0	public: int TextDropWidget::SetHighlight(int)
 		0x4F1C30	public: int TextDropWidget::Inc(void)
 		0x4F1C40	public: int TextDropWidget::Dec(void)
 		0x4F1C50	public: int TextDropWidget::IncDrop(void)
 		0x4F1C80	public: int TextDropWidget::DecDrop(void)
 		0x4F1CB0	public: int TextDropWidget::Capture(float,float)
 		0x4F1CF0	public: void TextDropWidget::Switch(int,class Vector4 &)
 		0x4F1D10	public: virtual void TextDropWidget::Update(void)
 		0x4F1D20	public: int TextDropWidget::IsActive(void)
 		0x4F1D30	public: void TextDropWidget::SetActive(int)
 		0x4F1D40	public: void TextDropWidget::SetDisabledMask(long)
 		0x4F1D60	public: long TextDropWidget::GetDisabledMask(void)
 		0x4F1D70	public: virtual void * TextDropWidget::`scalar deleting destructor'(unsigned int)
 		0x4F1DA0	public: mmDropDown::mmDropDown(void)
 		0x4F1E20	public: virtual mmDropDown::~mmDropDown(void)
 		0x4F1EA0	public: void mmDropDown::Init(void *,float,float,float,float,class string,int)
 		0x4F2020	public: void mmDropDown::InitString(class string)
 		0x4F2420	private: void mmDropDown::SetString(class string)
 		0x4F2510	public: void mmDropDown::GetCurrentString(char *,int)
 		0x4F2560	public: void mmDropDown::SetDisabledColors(void)
 		0x4F25E0	public: int mmDropDown::FindFirstEnabled(void)
 		0x4F2610	public: void mmDropDown::SetHighlight(int)
 		0x4F2680	public: int mmDropDown::GetHit(float,float)
 		0x4F2750	public: virtual void mmDropDown::Update(void)
 		0x4F2760	public: float mmDropDown::GetXmin(void)
 		0x4F2770	public: float mmDropDown::GetYmin(void)
 		0x4F2780	public: float mmDropDown::GetW(void)
 		0x4F2790	public: float mmDropDown::GetH(void)
 		0x4F27A0	public: virtual void * mmDropDown::`scalar deleting destructor'(unsigned int)
 		0x4F27D0	public: VSWidget::VSWidget(void)
 		0x4F2860	public: virtual VSWidget::~VSWidget(void)
 		0x4F28F0	public: void VSWidget::Init(float,float,float,float,int *,class datCallback,int)
 		0x4F2950	public: void VSWidget::LoadBitmap(void)
 		0x4F2A90	public: void VSWidget::CalcTroughRatio(float)
 		0x4F2B00	public: void VSWidget::SetHotSpots(void)
 		0x4F2B70	public: void VSWidget::SyncData(void)
 		0x4F2BB0	public: float VSWidget::Inc(void)
 		0x4F2C00	public: float VSWidget::Dec(void)
 		0x4F2C60	public: void VSWidget::SetStep(int,float)
 		0x4F2CD0	public: void VSWidget::SetTrough(float)
 		0x4F2D60	public: virtual void VSWidget::Update(void)
 		0x4F2D90	public: void VSWidget::Switch(int,float,float)
 		0x4F2DE0	public: int VSWidget::Action(union eqEvent,float,float,int)
 		0x4F2EA0	public: void VSWidget::EvalMouseXY(float,float,int)
 		0x4F3020	public: virtual void VSWidget::Cull(void)
 		0x4F3190	public: virtual void * VSWidget::`scalar deleting destructor'(unsigned int)
 		0x4F31C0	public: mmSlider::mmSlider(void)
 		0x4F3250	public: virtual mmSlider::~mmSlider(void)
 		0x4F3310	public: void mmSlider::Init(char *,class uiWidget *,float,float,float,float,int,float,float,int,int)
 		0x4F3370	public: void mmSlider::LoadBitmap(char *)
 		0x4F3510	public: void mmSlider::SetReadWrite(int)
 		0x4F3530	public: int mmSlider::IsReadWrite(void)
 		0x4F3540	public: float mmSlider::SetValue(float)
 		0x4F35A0	public: float mmSlider::GetScreenHeight(void)
 		0x4F35C0	public: float mmSlider::FudgeWidth(void)
 		0x4F35F0	public: void mmSlider::SetPosition(float,float)
 		0x4F3610	public: void mmSlider::GetSliderHotSpots(float &,float &,float &,float &,float &,float &)
 		0x4F36C0	public: void mmSlider::UpdatePosition(void)
 		0x4F36F0	public: float mmSlider::Inc(void)
 		0x4F3710	public: float mmSlider::Dec(void)
 		0x4F3730	public: void mmSlider::SetStep(float)
 		0x4F37A0	public: void mmSlider::SetRange(float,float)
 		0x4F3800	public: virtual void mmSlider::Update(void)
 		0x4F3820	public: virtual void mmSlider::Cull(void)
 		0x4F39B0	public: virtual void * mmSlider::`scalar deleting destructor'(unsigned int)
 		0x4F39E0	public: mmToggle::mmToggle(void)
 		0x4F3A00	public: virtual mmToggle::~mmToggle(void)
 		0x4F3A60	public: void mmToggle::Init(char *,float,float,float,float)
 		0x4F3B00	private: void mmToggle::LoadBitmap(char *)
 		0x4F3B40	private: void mmToggle::SetSize(float,float)
 		0x4F3BF0	public: virtual void mmToggle::Update(void)
 		0x4F3C10	public: virtual void mmToggle::Cull(void)
 		0x4F3C80	public: virtual void * mmToggle::`scalar deleting destructor'(unsigned int)
 		0x4F3CB0	public: mmToggle2::mmToggle2(void)
 		0x4F3CD0	public: virtual mmToggle2::~mmToggle2(void)
 		0x4F3D30	public: void mmToggle2::Init(char *,float,float,int *)
 		0x4F3D60	private: void mmToggle2::LoadBitmap(char *)
 		0x4F3DC0	public: void mmToggle2::SetPosition(float,float)
 		0x4F3E60	public: virtual void mmToggle2::Update(void)
 		0x4F3E80	public: virtual void mmToggle2::Cull(void)
 		0x4F3F20	public: virtual void * mmToggle2::`scalar deleting destructor'(unsigned int)
 		0x4F3F50	void AutoDetect(int)
 		0x4F4280	public: GraphicsOptions::GraphicsOptions(int)
 		0x4F4D70	void SetupResChoices(void)
 		0x4F50D0	public: virtual GraphicsOptions::~GraphicsOptions(void)
 		0x4F5140	public: void GraphicsOptions::SetResolution(void)
 		0x4F5150	public: void GraphicsOptions::TogglePeds(void)
 		0x4F5170	public: void GraphicsOptions::SetLightQuality(void)
 		0x4F5220	public: void GraphicsOptions::SetRenderer(void)
 		0x4F5230	public: virtual void GraphicsOptions::PreSetup(void)
 		0x4F52E0	public: virtual void GraphicsOptions::ResetDefaultAction(void)
 		0x4F53A0	public: virtual void GraphicsOptions::CancelAction(void)
 		0x4F53B0	public: virtual void GraphicsOptions::DoneAction(void)
 		0x4F53F0	public: void GraphicsOptions::FocusDescription(void *,void *)
 		0x4F5420	public: virtual void * GraphicsOptions::`scalar deleting destructor'(unsigned int)
 		0x4F5450	public: virtual void OptionsBase::StoreCurrentSetup(void)
 		0x4F5460	public: virtual int OptionsBase::IsAnOptionMenu(void)
 		0x4F5470	public: VehicleSelectBase::VehicleSelectBase(int)
 		0x4F55F0	public: void VehicleSelectBase::IncColor(void)
 		0x4F56B0	public: void VehicleSelectBase::DecColor(void)
 		0x4F5780	public: void VehicleSelectBase::IncTrans(void)
 		0x4F5790	public: void VehicleSelectBase::DecTrans(void)
 		0x4F57A0	public: void VehicleSelectBase::ColorCB(void)
 		0x4F57C0	public: void VehicleSelectBase::InitCarSelection(int,float,float,float,float)
 		0x4F68F0	public: virtual VehicleSelectBase::~VehicleSelectBase(void)
 		0x4F6A00	public: virtual void VehicleSelectBase::PreSetup(void)
 		0x4F6AD0	public: virtual void VehicleSelectBase::PostSetup(void)
 		0x4F6AF0	public: void VehicleSelectBase::AllSetCar(char *,int)
 		0x4F6B40	public: void VehicleSelectBase::TDPickCB(void)
 		0x4F6B50	public: virtual void VehicleSelectBase::Reset(void)
 		0x4F6B60	public: virtual void VehicleSelectBase::Update(void)
 		0x4F6C00	public: char * VehicleSelectBase::GetCarTitle(int,char *,short,class string *)
 		0x4F6D30	public: int VehicleSelectBase::CurrentVehicleIsLocked(void)
 		0x4F6D90	public: void VehicleSelectBase::SetLastUnlockedVehicle(void)
 		0x4F6DF0	public: void VehicleSelectBase::CarMod(int &)
 		0x4F6E20	public: void VehicleSelectBase::SetPick(int,short)
 		0x4F7120	public: void VehicleSelectBase::ShowCarDesc(void)
 		0x4F7340	public: int VehicleSelectBase::LoadStats(char *)
 		0x4F73E0	float max(float,float)
 		0x4F7400	float min(float,float)
 		0x4F7420	public: void VehicleSelectBase::AssignVehicleStats(int,float,float,float,float)
 		0x4F7590	public: void VehicleSelectBase::FillStats(void)
 		0x4F75E0	public: void VehicleSelectBase::SetLockedLabel(void)
 		0x4F7770	public: void VehicleSelectBase::LockColor(void)
 		0x4F77F0	public: void VehicleSelectBase::FocusDescription(int,int)
 		0x4F7960	public: virtual void * VehicleSelectBase::`scalar deleting destructor'(unsigned int)
 		0x4F7990	public: virtual void * asDofCS::`vector deleting destructor'(unsigned int)
 		0x4F79F0	public: virtual asDofCS::~asDofCS(void)
 		0x4F7A00	public: virtual void * mmVehicleForm::`vector deleting destructor'(unsigned int)
 		0x4F7A60	public: void VehicleSelectBase::DecCar(void)
 		0x4F7A70	public: void VehicleSelectBase::IncCar(void)
 		0x4F7A80	public: void VehicleSelectBase::SetShowcaseFlag(void)
 		0x4F7A90	public: int mmVehInfo::IsValid(void)
 		0x4F7AA0	public: AudioOptions::AudioOptions(int)
 		0x4F86D0	public: virtual AudioOptions::~AudioOptions(void)
 		0x4F8750	public: virtual void AudioOptions::PreSetup(void)
 		0x4F87A0	public: void AudioOptions::SetSFXVolume(void)
 		0x4F8800	public: void AudioOptions::SetMusicVolume(void)
 		0x4F8860	public: void AudioOptions::SetBalance(void)
 		0x4F88D0	public: void AudioOptions::SetQuality(void)
 		0x4F8950	public: void AudioOptions::SetStereoFX(void)
 		0x4F89A0	public: virtual void AudioOptions::StoreCurrentSetup(void)
 		0x4F89B0	public: virtual void AudioOptions::ResetDefaultAction(void)
 		0x4F8A90	public: virtual void AudioOptions::CancelAction(void)
 		0x4F8B20	public: virtual void AudioOptions::DoneAction(void)
 		0x4F8B30	public: void AudioOptions::SetAudioState(void)
 		0x4F8CB0	public: void AudioOptions::SetMusic(void)
 		0x4F8CD0	public: void AudioOptions::SetAmbient(void)
 		0x4F8D00	public: void AudioOptions::SetSoundFX(void)
 		0x4F8D20	public: void AudioOptions::SetCommentary(void)
 		0x4F8D50	public: int AudioOptions::FindDevice(char *)
 		0x4F8DD0	public: char * AudioOptions::GetCurrentDeviceName(void)
 		0x4F8DF0	public: void AudioOptions::ResetStereo(void)
 		0x4F8E10	public: void AudioOptions::ResetSoundFX(void)
 		0x4F8E40	public: void AudioOptions::ResetMusic(void)
 		0x4F8E70	public: void AudioOptions::ResetAmbient(void)
 		0x4F8EA0	public: void AudioOptions::ResetSoundQuality(void)
 		0x4F8EE0	public: void AudioOptions::ResetCommentary(void)
 		0x4F8F00	public: void AudioOptions::SetDevice(int)
 		0x4F8FA0	public: void AudioOptions::ToggleMusic(void)
 		0x4F9090	public: void AudioOptions::ToggleAmbient(void)
 		0x4F90D0	public: void AudioOptions::LoadUIMusicCSV(char *)
 		0x4F91C0	public: void AudioOptions::FocusDescription(int,int)
 		0x4F9310	public: virtual void * AudioOptions::`scalar deleting destructor'(unsigned int)
 		0x4F9340	public: Dialog_Eject::Dialog_Eject(int,float,float,float,float,char *)
 		0x4F9520	public: virtual Dialog_Eject::~Dialog_Eject(void)
 		0x4F9590	public: virtual void Dialog_Eject::PostSetup(void)
 		0x4F95A0	public: virtual void Dialog_Eject::PreSetup(void)
 		0x4F95B0	public: void Dialog_Eject::BootButtonCB(void)
 		0x4F9610	public: void Dialog_Eject::AddName(char const *,unsigned long,int)
 		0x4F96B0	public: void Dialog_Eject::RemoveName(char const *,unsigned long)
 		0x4F9800	public: void Dialog_Eject::RemoveName(unsigned long)
 		0x4F9940	public: void Dialog_Eject::ClearNames(void)
 		0x4F99C0	public: void Dialog_Eject::PostNames(void)
 		0x4F99F0	public: void Dialog_Eject::SetBootCB(class datCallback)
 		0x4F9A10	public: int Dialog_Eject::FindRosterName(char const *)
 		0x4F9A80	public: int Dialog_Eject::FindRosterName(unsigned long)
 		0x4F9AB0	public: virtual void * Dialog_Eject::`scalar deleting destructor'(unsigned int)
 		0x4F9AE0	public: Dialog_City2::Dialog_City2(int,float,float,float,float,char *)
 		0x4F9E10	public: virtual Dialog_City2::~Dialog_City2(void)
 		0x4F9E80	public: virtual void Dialog_City2::PreSetup(void)
 		0x4F9E90	public: virtual void Dialog_City2::PostSetup(void)
 		0x4F9EA0	public: void Dialog_City2::ScrollCB(void)
 		0x4F9EB0	public: void Dialog_City2::CancelCB(void)
 		0x4F9EE0	public: void Dialog_City2::DoneCB(void)
 		0x4F9F80	public: void Dialog_City2::SetCurrentCity(int)
 		0x4F9FC0	public: virtual void * Dialog_City2::`scalar deleting destructor'(unsigned int)
 		0x4F9FF0	public: virtual void * mmCompCity::`vector deleting destructor'(unsigned int)
 		0x4FA050	public: Dialog_ReplayEdit::Dialog_ReplayEdit(int,float,float,float,float,char *)
 		0x4FA1E0	public: virtual Dialog_ReplayEdit::~Dialog_ReplayEdit(void)
 		0x4FA1F0	public: virtual void Dialog_ReplayEdit::PreSetup(void)
 		0x4FA200	public: void Dialog_ReplayEdit::ReplayDescCallback(void)
 		0x4FA210	public: void Dialog_ReplayEdit::SetDesc(char *)
 		0x4FA280	public: virtual void * Dialog_ReplayEdit::`scalar deleting destructor'(unsigned int)
 		0x4FA2B0	public: Dialog_Replay::Dialog_Replay(int,float,float,float,float,char *)
 		0x4FA6F0	public: virtual Dialog_Replay::~Dialog_Replay(void)
 		0x4FA7A0	public: virtual void Dialog_Replay::PreSetup(void)
 		0x4FA7B0	public: virtual void Dialog_Replay::PostSetup(void)
 		0x4FA7C0	public: void Dialog_Replay::ScrollCB(void)
 		0x4FA7E0	public: void Dialog_Replay::CancelCB(void)
 		0x4FA810	public: void Dialog_Replay::DoneCB(void)
 		0x4FA830	public: void Dialog_Replay::EditCB(void)
 		0x4FA840	public: void Dialog_Replay::SetDescription(char *)
 		0x4FA890	public: char * Dialog_Replay::GetDescription(void)
 		0x4FA9A0	public: void Dialog_Replay::DeleteCB(void)
 		0x4FAA60	public: void Dialog_Replay::SetCurrentReplay(int)
 		0x4FAAB0	public: char * Dialog_Replay::GetSelectedReplay(void)
 		0x4FAAF0	public: void Dialog_Replay::SetDriverStats(char *,char *,char *)
 		0x4FAB50	bool isReplayFile(char const *)
 		0x4FABC0	void LoadDlgReplayCB(char const *,bool,void *)
 		0x4FAC70	public: void Dialog_Replay::LoadAll(void)
 		0x4FAC90	public: virtual void * Dialog_Replay::`scalar deleting destructor'(unsigned int)
 		0x4FACC0	public: virtual void * mmCompReplay::`vector deleting destructor'(unsigned int)
 		0x4FAD20	public: Dialog_Host::Dialog_Host(int,float,float,float,float,char *)
 		0x4FAF40	public: virtual Dialog_Host::~Dialog_Host(void)
 		0x4FAF50	public: virtual void Dialog_Host::PreSetup(void)
 		0x4FAF90	public: void Dialog_Host::PasswordCallback(void)
 		0x4FAFA0	public: void Dialog_Host::Clear(void)
 		0x4FAFE0	public: virtual void * Dialog_Host::`scalar deleting destructor'(unsigned int)
 		0x4FB010	public: Dialog_Password::Dialog_Password(int,float,float,float,float,char *)
 		0x4FB1A0	public: virtual Dialog_Password::~Dialog_Password(void)
 		0x4FB1B0	public: virtual void Dialog_Password::PreSetup(void)
 		0x4FB1C0	public: void Dialog_Password::PasswordCallback(void)
 		0x4FB1D0	public: virtual void * Dialog_Password::`scalar deleting destructor'(unsigned int)
 		0x4FB200	public: Dialog_RaceEnvironment::Dialog_RaceEnvironment(int,float,float,float,float,char *)
 		0x4FB8D0	public: virtual Dialog_RaceEnvironment::~Dialog_RaceEnvironment(void)
 		0x4FB930	public: virtual void Dialog_RaceEnvironment::PreSetup(void)
 		0x4FB980	public: void Dialog_RaceEnvironment::ControlPedSlider(void)
 		0x4FB9A0	public: void Dialog_RaceEnvironment::SetMultiRaceOptions(int)
 		0x4FB9E0	public: void Dialog_RaceEnvironment::DoneCallback(void)
 		0x4FBA30	public: void Dialog_RaceEnvironment::CancelCallback(void)
 		0x4FBA40	public: virtual void * Dialog_RaceEnvironment::`scalar deleting destructor'(unsigned int)
 		0x4FBA70	public: Dialog_HallOfFame::Dialog_HallOfFame(int,float,float,float,float,char *)
 		0x4FBFC0	public: virtual Dialog_HallOfFame::~Dialog_HallOfFame(void)
 		0x4FC030	public: virtual void Dialog_HallOfFame::PreSetup(void)
 		0x4FC040	public: void Dialog_HallOfFame::AddRaceRecord(int,char *,char *,char *,int,char *,char *)
 		0x4FC570	public: void Dialog_HallOfFame::ResetRaceRecord(void)
 		0x4FC600	public: void Dialog_HallOfFame::SortByCity(void)
 		0x4FC620	public: void Dialog_HallOfFame::SetSortState(void)
 		0x4FC6A0	public: void Dialog_HallOfFame::InitRaceRecord(void)
 		0x4FC840	public: virtual void * Dialog_HallOfFame::`scalar deleting destructor'(unsigned int)
 		0x4FC870	public: Dialog_DriverRec::Dialog_DriverRec(int,float,float,float,float,char *)
 		0x4FCD00	public: virtual Dialog_DriverRec::~Dialog_DriverRec(void)
 		0x4FCD70	public: virtual void Dialog_DriverRec::PreSetup(void)
 		0x4FCD80	public: void Dialog_DriverRec::InitDriverRecord(int)
 		0x4FCE50	public: int Dialog_DriverRec::AddDriverRecord(int,char *,int,float,char *,int)
 		0x4FD270	public: void Dialog_DriverRec::ResetDriverRecord(void)
 		0x4FD300	public: void Dialog_DriverRec::SetRecordPosition(int)
 		0x4FD320	public: void Dialog_DriverRec::SetSortState(void)
 		0x4FD380	public: void Dialog_DriverRec::SetCityState(void)
 		0x4FD3A0	public: virtual void * Dialog_DriverRec::`scalar deleting destructor'(unsigned int)
 		0x4FD3D0	public: Dialog_Message::Dialog_Message(int,float,float,float,float,char *)
 		0x4FD4F0	public: void Dialog_Message::Init(int,char *,char *)
 		0x4FD560	public: virtual Dialog_Message::~Dialog_Message(void)
 		0x4FD570	public: virtual void Dialog_Message::PreSetup(void)
 		0x4FD580	public: virtual void * Dialog_Message::`scalar deleting destructor'(unsigned int)
 		0x4FD5B0	public: Dialog_NewPlayer::Dialog_NewPlayer(int,float,float,float,float,char *)
 		0x4FD910	public: virtual Dialog_NewPlayer::~Dialog_NewPlayer(void)
 		0x4FD920	public: void Dialog_NewPlayer::EnterNewPlayer(void)
 		0x4FD930	public: virtual void Dialog_NewPlayer::PreSetup(void)
 		0x4FD960	public: virtual void * Dialog_NewPlayer::`scalar deleting destructor'(unsigned int)
 		0x4FD990	public: Dialog_Serial::Dialog_Serial(int,float,float,float,float,char *)
 		0x4FE340	public: virtual Dialog_Serial::~Dialog_Serial(void)
 		0x4FE3A0	public: virtual void Dialog_Serial::PreSetup(void)
 		0x4FE3B0	public: void Dialog_Serial::IPAddressCallback(void)
 		0x4FE3C0	public: void Dialog_Serial::BuildComs(void)
 		0x4FE480	public: struct NETCOMMPACK * Dialog_Serial::GetCommPack(void)
 		0x4FE490	public: virtual void * Dialog_Serial::`scalar deleting destructor'(unsigned int)
 		0x4FE4C0	public: Dialog_ControlAssign::Dialog_ControlAssign(int,float,float,float,float,char *)
 		0x4FE5D0	public: virtual Dialog_ControlAssign::~Dialog_ControlAssign(void)
 		0x4FE5E0	public: virtual void Dialog_ControlAssign::PreSetup(void)
 		0x4FE5F0	public: virtual void * Dialog_ControlAssign::`scalar deleting destructor'(unsigned int)
 		0x4FE620	public: Dialog_TCPIP::Dialog_TCPIP(int,float,float,float,float,char *)
 		0x4FE7B0	public: virtual Dialog_TCPIP::~Dialog_TCPIP(void)
 		0x4FE7C0	public: virtual void Dialog_TCPIP::PreSetup(void)
 		0x4FE7D0	public: void Dialog_TCPIP::IPAddressCallback(void)
 		0x4FE7E0	public: void Dialog_TCPIP::SetIPAddress(char *)
 		0x4FE850	public: virtual void * Dialog_TCPIP::`scalar deleting destructor'(unsigned int)
 		0x4FE880	public: NetArena::NetArena(int)
 		0x4FF140	public: virtual NetArena::~NetArena(void)
 		0x4FF230	public: virtual void NetArena::PreSetup(void)
 		0x4FF240	public: void NetArena::EnablePlayButton(void)
 		0x4FF250	public: void NetArena::DisablePlayButton(void)
 		0x4FF260	public: void NetArena::ResetGameChat(void)
 		0x4FF320	public: void NetArena::AddGameChatLine(char *)
 		0x4FF3C0	public: void NetArena::PostChatMessages(void)
 		0x4FF490	public: void NetArena::ChatEntry(void)
 		0x4FF560	public: int NetArena::RetrieveChatLine(char *)
 		0x4FF5B0	public: int NetArena::FindRosterName(char *)
 		0x4FF620	public: void NetArena::AddRosterName(char *)
 		0x4FF640	public: void NetArena::AddRosterName(struct LocString *,struct LocString *,struct LocString *,unsigned long,int,int)
 		0x4FF840	public: void NetArena::RemoveRosterEntry(int)
 		0x4FF910	public: void NetArena::ResetRoster(void)
 		0x4FF9A0	public: void NetArena::RemoveRosterName(char *)
 		0x4FF9E0	public: void NetArena::SetStatus(unsigned long,int,int)
 		0x4FFA40	public: bool NetArena::GetStatus(unsigned long)
 		0x4FFA90	public: char * NetArena::GetRaceName(void)
 		0x4FFD00	public: void NetArena::PostHostSettings(int)
 		0x5002B0	public: void NetArena::PostPlayerInfo(struct LocString *,struct LocString *,struct LocString *)
 		0x500360	public: void NetArena::SyncJoin(void)
 		0x500380	public: void NetArena::LateJoin(void)
 		0x5003A0	public: void NetArena::SetHost(int)
 		0x500430	public: void NetArena::TeamCallback(void)
 		0x500440	public: void NetArena::SetTeamWidgets(void)
 		0x5004E0	public: void NetArena::LoadRaceMap(void)
 		0x500570	public: void NetArena::ChangeRosterData(struct LocString *,unsigned long,int,int)
 		0x5005E0	public: void NetArena::ShowRosterTeam(int)
 		0x500620	public: void NetArena::SetMyStatus(int)
 		0x500670	public: virtual void * NetArena::`scalar deleting destructor'(unsigned int)
 		0x5006A0	public: HostRaceMenu::HostRaceMenu(int)
 		0x5007E0	public: virtual HostRaceMenu::~HostRaceMenu(void)
 		0x500870	public: virtual void HostRaceMenu::PreSetup(void)
 		0x500890	public: virtual void HostRaceMenu::InitCRWidgets(void)
 		0x501230	public: virtual void HostRaceMenu::SetCRWidgets(int)
 		0x501330	public: void HostRaceMenu::SetLimitControl(void)
 		0x5014E0	public: int HostRaceMenu::EncodeCRData(void)
 		0x501530	public: void HostRaceMenu::DecodeCRData(int)
 		0x5015A0	public: void HostRaceMenu::GetLimit(int &,int &)
 		0x5015F0	public: void HostRaceMenu::SetLimit(int &,int &)
 		0x501670	public: void HostRaceMenu::SetGoldMass(int)
 		0x5016A0	public: int HostRaceMenu::GetGoldMass(void)
 		0x5016B0	public: int HostRaceMenu::GetLimitVal(int &)
 		0x501700	public: int HostRaceMenu::GetGoldMassVal(void)
 		0x501710	public: void HostRaceMenu::SetGameClassCallback(void)
 		0x501720	public: void HostRaceMenu::LimitInc(void)
 		0x501770	public: void HostRaceMenu::LimitDec(void)
 		0x5017C0	public: void HostRaceMenu::MassInc(void)
 		0x5017F0	public: void HostRaceMenu::MassDec(void)
 		0x501820	public: virtual void * HostRaceMenu::`scalar deleting destructor'(unsigned int)
 		0x501850	void FocusThis(void)
 		0x501860	public: ControlSetup::ControlSetup(int)
 		0x501A60	public: virtual ControlSetup::~ControlSetup(void)
 		0x501AE0	public: void ControlSetup::CreateDeviceOptions(void)
 		0x502020	public: void ControlSetup::DeactivateAllDeviceOptions(void)
 		0x502080	public: void ControlSetup::ActivateDeviceOptions(void)
 		0x502360	public: float ControlSetup::SetControlPosition(class uiWidget *,float,float)
 		0x502380	public: void ControlSetup::POVCB(void)
 		0x502390	public: void ControlSetup::SetSensitivityCB(void)
 		0x5023A0	public: void ControlSetup::ControlSelect(void)
 		0x5023F0	public: virtual void ControlSetup::PreSetup(void)
 		0x502430	public: void ControlSetup::SetFFPermissions(void)
 		0x502470	public: void ControlSetup::InitCustomControls(void)
 		0x502500	public: virtual void ControlSetup::Update(void)
 		0x502520	public: virtual void ControlSetup::StoreCurrentSetup(void)
 		0x502530	public: virtual void ControlSetup::ResetDefaultAction(void)
 		0x502570	public: void ControlSetup::LaunchJoyCpl(void)
 		0x502620	CalibrateWatcher
 		0x502700	public: virtual void ControlSetup::CancelAction(void)
 		0x502710	public: virtual void ControlSetup::DoneAction(void)
 		0x502720	public: void ControlSetup::FocusDescription(void *,void *)
 		0x502750	public: virtual void * ControlSetup::`scalar deleting destructor'(unsigned int)
 		0x502780	public: ControlCustom::ControlCustom(int)
 		0x502820	public: virtual ControlCustom::~ControlCustom(void)
 		0x502830	public: void ControlCustom::BadAssignCB(void)
 		0x502880	public: void ControlCustom::ClearBadAssignment(void)
 		0x502890	public: void ControlCustom::CancelBadAssignment(void)
 		0x5028B0	public: void ControlCustom::VerifyBadAssignment(void)
 		0x5028D0	public: virtual void ControlCustom::ResetDefaultAction(void)
 		0x5028F0	public: virtual void ControlCustom::DoneAction(void)
 		0x502900	public: virtual void ControlCustom::CancelAction(void)
 		0x502920	public: virtual void * ControlCustom::`scalar deleting destructor'(unsigned int)
 		0x502950	public: OptionsMenu::OptionsMenu(int)
 		0x502C70	public: virtual OptionsMenu::~OptionsMenu(void)
 		0x502C80	public: virtual void OptionsMenu::PreSetup(void)
 		0x502CC0	public: virtual void OptionsMenu::PostSetup(void)
 		0x502CE0	public: void OptionsMenu::FocusDescription(int,int)
 		0x502D10	public: virtual void * OptionsMenu::`scalar deleting destructor'(unsigned int)
 		0x502D40	public: CrashCourseIntro::CrashCourseIntro(int)
 		0x502E80	public: virtual CrashCourseIntro::~CrashCourseIntro(void)
 		0x502E90	public: virtual void CrashCourseIntro::PreSetup(void)
 		0x502EB0	public: virtual void CrashCourseIntro::PostSetup(void)
 		0x502EC0	public: virtual void * CrashCourseIntro::`scalar deleting destructor'(unsigned int)
 		0x502EF0	public: ccStatus::ccStatus(void)
 		0x502F20	public: virtual ccStatus::~ccStatus(void)
 		0x502F80	public: void ccStatus::LoadBitmap(char *,int,int,int)
 		0x502FF0	public: virtual void ccStatus::Update(void)
 		0x503010	public: virtual void ccStatus::Cull(void)
 		0x503060	public: void ccStatus::SetStatus(short)
 		0x503070	public: CrashCourse::CrashCourse(int)
 		0x503710	public: virtual CrashCourse::~CrashCourse(void)
 		0x503790	public: void CrashCourse::SetRaceGrade(int,int)
 		0x5037C0	public: virtual void CrashCourse::PreSetup(void)
 		0x503960	public: void CrashCourse::GameCallback(void)
 		0x503980	public: void CrashCourse::SetEnvironment(void)
 		0x503BD0	public: void CrashCourse::SetRaceState(void)
 		0x503CF0	public: void CrashCourse::ChangeLocalVals(void)
 		0x503F00	public: void CrashCourse::FocusDescription(int,int)
 		0x503F10	public: void CrashCourse::SetProgressMask(int)
 		0x503F30	public: void CrashCourse::SetBlitzMask(int)
 		0x503F50	public: void CrashCourse::SetCheckpointMask(int)
 		0x503F70	public: void CrashCourse::IncRaceName(void)
 		0x504010	public: void CrashCourse::DecRaceName(void)
 		0x504080	public: void CrashCourse::SetVehicleNext(bool)
 		0x5040D0	public: virtual void * ccStatus::`scalar deleting destructor'(unsigned int)
 		0x504100	public: virtual void * CrashCourse::`scalar deleting destructor'(unsigned int)
 		0x504130	public: NetSelectMenu::NetSelectMenu(int)
 		0x5048B0	public: virtual NetSelectMenu::~NetSelectMenu(void)
 		0x504930	public: virtual void NetSelectMenu::PreSetup(void)
 		0x5049B0	public: virtual void NetSelectMenu::PostSetup(void)
 		0x5049D0	public: void NetSelectMenu::HostCB(void)
 		0x5049E0	public: void NetSelectMenu::JoinCB(void)
 		0x5049F0	public: int NetSelectMenu::GetHostJoin(void)
 		0x504A00	public: void NetSelectMenu::FocusDescription(int,int)
 		0x504AA0	public: void NetSelectMenu::SetDescription(struct LocString *)
 		0x504AB0	public: void NetSelectMenu::JoinCallback(void)
 		0x504AC0	public: void NetSelectMenu::ShowTCPIPNetSessions(void)
 		0x504AD0	public: void NetSelectMenu::DisableSessions(void)
 		0x504AE0	public: void NetSelectMenu::ProtocolBack(void)
 		0x504B00	public: void NetSelectMenu::SetNetname(char *)
 		0x504B40	public: void NetSelectMenu::SetPhoneNumber(char *)
 		0x504B60	public: void NetSelectMenu::SetIPAddress(char *)
 		0x504B80	public: class UITextScroll * NetSelectMenu::GetSessions(void)
 		0x504B90	public: int NetSelectMenu::GetSessionID(void)
 		0x504BA0	public: void NetSelectMenu::SetSession(char *,int)
 		0x504BD0	public: void NetSelectMenu::IPAddressCallback(void)
 		0x504BF0	public: void NetSelectMenu::BuildComs(void)
 		0x504CE0	public: void NetSelectMenu::SetComs(void)
 		0x504DE0	public: void NetSelectMenu::ReparentWidgets(int)
 		0x504DF0	public: void NetSelectMenu::WidgetSwitch(int,int)
 		0x504E00	public: void NetSelectMenu::AddWidgetToList(int,class uiWidget *)
 		0x504E10	public: void NetSelectMenu::AddModem(char *,int)
 		0x504F20	public: void NetSelectMenu::ClearProtocol(void)
 		0x504F30	public: void NetSelectMenu::SetIPXButton(int)
 		0x504F60	public: void NetSelectMenu::SetTCPLocalButton(int)
 		0x504F70	public: void NetSelectMenu::SetTCPNetButton(int)
 		0x504FA0	public: void NetSelectMenu::SetModemButton(int)
 		0x504FD0	public: void NetSelectMenu::SetSerialButton(int)
 		0x505000	public: struct NETCOMMPACK * NetSelectMenu::GetCommPack(void)
 		0x505010	public: void NetSelectMenu::NetNameCB(void)
 		0x505040	public: void NetSelectMenu::EnableSearchLabel(bool)
 		0x505070	public: string::string(char const *)
 		0x5050E0	public: virtual void * NetSelectMenu::`scalar deleting destructor'(unsigned int)
 		0x505110	public: RaceMenu::RaceMenu(int)
 		0x5051E0	public: virtual RaceMenu::~RaceMenu(void)
 		0x5051F0	public: int RaceMenu::GetRaceID(void)
 		0x505280	public: void RaceMenu::SetProgressMask(int)
 		0x5052A0	public: void RaceMenu::SetBlitzMask(int)
 		0x5052C0	public: void RaceMenu::SetCheckpointMask(int)
 		0x5052E0	public: void RaceMenu::SetCircuitMask(int)
 		0x505300	public: char * RaceMenu::GetRaceName(enum dgGameMode,int)
 		0x505420	public: virtual void * RaceMenu::`scalar deleting destructor'(unsigned int)
 		0x505450	public: virtual void RaceMenuBase::SetCRWidgets(int)
 		0x505460	public: virtual void RaceMenuBase::InitCRWidgets(void)
 		0x505470	public: VehShowcase::VehShowcase(int)
 		0x5055C0	public: virtual VehShowcase::~VehShowcase(void)
 		0x505620	public: virtual void VehShowcase::PreSetup(void)
 		0x505690	public: virtual void VehShowcase::PostSetup(void)
 		0x5056A0	public: virtual void * VehShowcase::`scalar deleting destructor'(unsigned int)
 		0x5056D0	public: Vehicle::Vehicle(int)
 		0x5057B0	public: virtual Vehicle::~Vehicle(void)
 		0x5057C0	public: void Vehicle::SetSubMenu(int)
 		0x5057E0	public: void Vehicle::SetSubMenuButtons(void)
 		0x505800	public: virtual void Vehicle::PreSetup(void)
 		0x505810	public: virtual void Vehicle::PostSetup(void)
 		0x505820	public: virtual void * Vehicle::`scalar deleting destructor'(unsigned int)
 		0x505850	void GetMidtownRegString(char *,int,char *,char *)
 		0x5058D0	public: AboutMenu::AboutMenu(int)
 		0x505AB0	public: virtual AboutMenu::~AboutMenu(void)
 		0x505AC0	public: virtual void AboutMenu::PreSetup(void)
 		0x505AE0	public: virtual void AboutMenu::Update(void)
 		0x505B50	public: virtual void AboutMenu::Cull(void)
 		0x505C00	public: virtual void * AboutMenu::`scalar deleting destructor'(unsigned int)
 		0x505C30	public: MainMenu::MainMenu(int)
 		0x506020	public: virtual MainMenu::~MainMenu(void)
 		0x5060A0	public: virtual void MainMenu::PreSetup(void)
 		0x5060B0	public: void MainMenu::EnableReplay(int)
 		0x5060D0	public: int MainMenu::IsReplayReadOnly(void)
 		0x5060E0	public: void MainMenu::InitDriver(void)
 		0x506560	public: void MainMenu::RemovePlayer(char *)
 		0x5067C0	public: void MainMenu::SetPlayerPick(int)
 		0x5067D0	public: void MainMenu::DecPlayer(void)
 		0x506800	public: void MainMenu::IncPlayer(void)
 		0x506830	public: void MainMenu::RemoveAllPlayers(void)
 		0x506840	public: void MainMenu::AddPlayer(char *)
 		0x506960	public: void MainMenu::TDPickCB(void)
 		0x506970	public: void MainMenu::DeleteCB(void)
 		0x506980	public: void MainMenu::EnterNewPlayer(void)
 		0x506990	public: void MainMenu::DisplayDriverInfo(char *,char *,char *,char *,char *,int)
 		0x506A50	public: void MainMenu::SetController(char *)
 		0x506A70	public: void MainMenu::SetNetName(char *)
 		0x506A80	public: void MainMenu::FocusDescription(int,int)
 		0x506AB0	public: virtual void * MainMenu::`scalar deleting destructor'(unsigned int)
 		0x506BD0	public: RaceMenuBase::RaceMenuBase(int)
 		0x506CC0	public: void RaceMenuBase::Init(int)
 		0x507D30	public: virtual RaceMenuBase::~RaceMenuBase(void)
 		0x507DC0	public: virtual void RaceMenuBase::PreSetup(void)
 		0x507DF0	public: void RaceMenuBase::FocusDescription(int,int)
 		0x507E40	public: void RaceMenuBase::WidgetOnOff(int,class uiWidget *)
 		0x507EB0	public: void RaceMenuBase::SetRW(void)
 		0x5082C0	public: void RaceMenuBase::CheatCallback(void)
 		0x5082D0	public: void RaceMenuBase::SyncRaceState(void)
 		0x508350	public: void RaceMenuBase::CityChange(void)
 		0x5084C0	public: void RaceMenuBase::AnotherCityChangeCB(void)
 		0x508540	public: void RaceMenuBase::GameCallback(void)
 		0x5085C0	public: void RaceMenuBase::LapsCallback(void)
 		0x5085D0	public: void RaceMenuBase::AICallback(void)
 		0x508620	public: void RaceMenuBase::ChangeLocalVals(void)
 		0x5088C0	public: void RaceMenuBase::SetStateRace(void)
 		0x508C90	public: void RaceMenuBase::LoadRaceMap(void)
 		0x508D20	public: void RaceMenuBase::DecRaceName(void)
 		0x508DD0	public: void RaceMenuBase::IncRaceName(void)
 		0x508E80	public: void RaceMenuBase::IncLocale(void)
 		0x508EB0	public: void RaceMenuBase::DecLocale(void)
 		0x508ED0	public: void RaceMenuBase::IncTime(void)
 		0x508F00	public: void RaceMenuBase::DecTime(void)
 		0x508F30	public: void RaceMenuBase::IncWeather(void)
 		0x508F60	public: void RaceMenuBase::DecWeather(void)
 		0x508F90	public: virtual void * RaceMenuBase::`scalar deleting destructor'(unsigned int)
 		0x508FC0	public: PUResults::PUResults(int,float,float,float,float,char *,int,int)
 		0x509120	public: void PUResults::Init320(void)
 		0x509600	public: void PUResults::Init640(void)
 		0x509B10	public: virtual PUResults::~PUResults(void)
 		0x509B20	public: void PUResults::AddTitle(struct LocString *,struct LocString *)
 		0x509B50	public: virtual void PUResults::Reset(void)
 		0x509B60	public: void PUResults::RosterRO(int)
 		0x509B80	public: void PUResults::RestartRO(int)
 		0x509BA0	public: int PUResults::IsRosterReadOnly(void)
 		0x509BB0	public: int PUResults::IsRaceMenuReadOnly(void)
 		0x509BC0	public: void PUResults::RaceMenuRO(int)
 		0x509BE0	public: void PUResults::AddName(int,char const *,float)
 		0x509CA0	public: void PUResults::AddName(int,char const *,char const *)
 		0x509D40	public: void PUResults::AddName(int,char const *,int)
 		0x509E10	public: void PUResults::AddLoser(int,char const *)
 		0x509E70	public: void PUResults::ClearNames(void)
 		0x509EE0	public: void PUResults::DisableNextRace(void)
 		0x509EF0	public: void PUResults::EnableNextRace(void)
 		0x509F00	public: void PUResults::SetMessage(struct LocString *)
 		0x509F20	public: virtual void * PUResults::`scalar deleting destructor'(unsigned int)
 		0x50A000	public: PUGraphics::PUGraphics(int,float,float,float,float)
 		0x50A4A0	public: virtual PUGraphics::~PUGraphics(void)
 		0x50A4B0	public: virtual void PUGraphics::PreSetup(void)
 		0x50A500	public: void PUGraphics::CancelAction(void)
 		0x50A510	public: void PUGraphics::SetFarClip(float)
 		0x50A530	public: void PUGraphics::FixClip(void)
 		0x50A580	public: void PUGraphics::RenderQualityCB(void)
 		0x50A590	public: virtual void * PUGraphics::`scalar deleting destructor'(unsigned int)
 		0x50A5C0	public: PUMain::PUMain(int,float,float,float,float,char *)
 		0x50A800	public: virtual PUMain::~PUMain(void)
 		0x50A810	public: void PUMain::RplRO(int)
 		0x50A830	public: void PUMain::RestartRO(int)
 		0x50A850	public: void PUMain::RaceMenuRO(int)
 		0x50A870	public: int PUMain::IsRaceMenuReadOnly(void)
 		0x50A880	public: virtual void * PUMain::`scalar deleting destructor'(unsigned int)
 		0x50A8B0	public: PURoster::PURoster(int,float,float,float,float)
 		0x50AA60	public: virtual PURoster::~PURoster(void)
 		0x50AA70	public: virtual void PURoster::Reset(void)
 		0x50AA80	public: void PURoster::BootButtonCB(void)
 		0x50AAE0	public: void PURoster::SetHost(int)
 		0x50AB50	public: void PURoster::AddName(char const *,unsigned long,int)
 		0x50AC30	public: void PURoster::RemoveName(char const *,unsigned long)
 		0x50AD70	public: void PURoster::RemoveName(unsigned long)
 		0x50AEA0	public: void PURoster::ClearNames(void)
 		0x50AF20	public: void PURoster::PostNames(void)
 		0x50AF50	public: void PURoster::SetBootCB(class datCallback)
 		0x50AF70	public: int PURoster::FindRosterName(char const *)
 		0x50AFE0	public: int PURoster::FindRosterName(unsigned long)
 		0x50B010	public: virtual void * PURoster::`scalar deleting destructor'(unsigned int)
 		0x50B040	public: PUQuit::PUQuit(int,float,float,float,float,char *)
 		0x50B1F0	public: virtual PUQuit::~PUQuit(void)
 		0x50B200	public: void PUQuit::EnableMigrateHost(bool)
 		0x50B240	public: virtual void * PUQuit::`scalar deleting destructor'(unsigned int)
 		0x50B270	public: PUReplay::PUReplay(int,float,float,float,float,char *)
 		0x50B530	public: virtual PUReplay::~PUReplay(void)
 		0x50B540	public: void PUReplay::SaveRO(int)
 		0x50B560	public: int PUReplay::GetSaveRO(void)
 		0x50B570	public: virtual void * PUReplay::`scalar deleting destructor'(unsigned int)
 		0x50B5A0	public: PUKey::PUKey(int,float,float,float,float)
 		0x50B640	public: virtual PUKey::~PUKey(void)
 		0x50B650	private: virtual void PUKey::PreSetup(void)
 		0x50B910	private: virtual void PUKey::PostSetup(void)
 		0x50B950	public: virtual void * PUKey::`scalar deleting destructor'(unsigned int)
 		0x50B980	public: PUReplaySave::PUReplaySave(int,float,float,float,float,char *)
 		0x50BAE0	public: virtual PUReplaySave::~PUReplaySave(void)
 		0x50BAF0	public: virtual void * PUReplaySave::`scalar deleting destructor'(unsigned int)
 		0x50BB20	public: PUChat::PUChat(int,float,float,float,float,char *)
 		0x50BC20	public: virtual PUChat::~PUChat(void)
 		0x50BC30	public: void PUChat::ClearChat(void)
 		0x50BC70	public: void PUChat::ChatEntry(void)
 		0x50BCD0	public: virtual void * PUChat::`scalar deleting destructor'(unsigned int)
 		0x50BD00	public: PUControl::PUControl(int,float,float,float,float)
 		0x50C090	public: virtual PUControl::~PUControl(void)
 		0x50C0F0	public: virtual void PUControl::PreSetup(void)
 		0x50C110	public: void PUControl::CancelAction(void)
 		0x50C130	public: void PUControl::SetRWStates(void)
 		0x50C1C0	public: void PUControl::ControlSelect(void)
 		0x50C1F0	public: void PUControl::SetSensitivityCB(void)
 		0x50C200	public: virtual void * PUControl::`scalar deleting destructor'(unsigned int)
 		0x50C230	public: PUDebug::PUDebug(int,float,float,float,float)
 		0x50C3F0	public: virtual PUDebug::~PUDebug(void)
 		0x50C400	public: void PUDebug::RecordCB(void)
 		0x50C410	public: virtual void * PUDebug::`scalar deleting destructor'(unsigned int)
 		0x50C440	public: PUOptions::PUOptions(int,float,float,float,float)
 		0x50C5E0	public: virtual PUOptions::~PUOptions(void)
 		0x50C5F0	public: virtual void * PUOptions::`scalar deleting destructor'(unsigned int)
 		0x50C620	public: PUAudioOptions::PUAudioOptions(int,float,float,float,float)
 		0x50C8E0	public: virtual PUAudioOptions::~PUAudioOptions(void)
 		0x50C8F0	public: void PUAudioOptions::SetWaveVolume(void)
 		0x50C910	public: void PUAudioOptions::SetCDVolume(void)
 		0x50C940	public: void PUAudioOptions::SetBalance(void)
 		0x50C980	public: virtual void PUAudioOptions::PreSetup(void)
 		0x50C990	public: void PUAudioOptions::CancelAction(void)
 		0x50CAC0	public: virtual void * PUAudioOptions::`scalar deleting destructor'(unsigned int)
 		0x50CAF0	public: PUExit::PUExit(int,float,float,float,float,char *)
 		0x50CC50	public: virtual PUExit::~PUExit(void)
 		0x50CC60	public: virtual void * PUExit::`scalar deleting destructor'(unsigned int)
 		0x50CC90	public: PUMenuBase::PUMenuBase(int,float,float,float,float,char *,bool)
 		0x50CE70	public: virtual PUMenuBase::~PUMenuBase(void)
 		0x50CEF0	public: class gfxBitmap * PUMenuBase::CreateDummyBitmap(void)
 		0x50CF90	public: float PUMenuBase::CreateTitle(int)
 		0x50CFD0	public: float PUMenuBase::AddPrevious(float,float,float,float)
 		0x50D050	public: void PUMenuBase::AddOKCancel(class datCallback,class datCallback)
 		0x50D0F0	public: float PUMenuBase::AddExit(float,float,float,float)
 		0x50D170	public: virtual void PUMenuBase::Update(void)
 		0x50D1A0	public: virtual void PUMenuBase::Cull(void)
 		0x50D1E0	public: void PUMenuBase::DisableExit(void)
 		0x50D1F0	public: void PUMenuBase::EnableExit(void)
 		0x50D200	public: virtual void * PUMenuBase::`scalar deleting destructor'(unsigned int)
 		0x50D230	public: OptionsBase::OptionsBase(int)
 		0x50D3C0	public: void OptionsBase::CreateTitle(struct LocString *)
 		0x50D3F0	public: virtual OptionsBase::~OptionsBase(void)
 		0x50D460	public: virtual void * OptionsBase::`scalar deleting destructor'(unsigned int)
 		0x50D490	[thunk]: `vcall'{80,{flat}}' }'
 		0x50D4A0	[thunk]: `vcall'{84,{flat}}' }'
 		0x50D4B0	public: virtual void OptionsBase::ResetDefaultAction(void)
 		0x50D4C0	public: ControlBase::ControlBase(void)
 		0x50D4D0	public: ControlBase::~ControlBase(void)
 		0x50D4E0	public: void ControlBase::InitSensitivity(void)
 		0x50D540	public: void ControlBase::SetSensitivity(void)
 		0x50D570	public: static void AudSoundBase::SetAgeAudioManagerPtr(class audManager *)
 		0x50D580	public: AudSoundBase::AudSoundBase(void)
 		0x50D5B0	public: AudSoundBase::AudSoundBase(class AudSoundBase *)
 		0x50D6D0	public: AudSoundBase::AudSoundBase(unsigned int,int,short)
 		0x50D7B0	public: virtual AudSoundBase::~AudSoundBase(void)
 		0x50D890	public: static void AudSoundBase::DeallocateStatics(void)
 		0x50D8D0	public: void AudSoundBase::SetSubPath(char *)
 		0x50D900	public: void AudSoundBase::SetExtension(char *)
 		0x50D930	public: void AudSoundBase::GetSubPathAndExtension(char *,char *)
 		0x50D9C0	public: static void AudSoundBase::SetDefSubPath(char *)
 		0x50D9E0	public: static void AudSoundBase::SetDefExtension(char *)
 		0x50DA00	private: class audObject * AudSoundBase::CreateDuplicateObject(int)
 		0x50DA30	public: void AudSoundBase::SetVolume(float)
 		0x50DA90	public: void AudSoundBase::SetAllVolumes(float)
 		0x50DAB0	public: void AudSoundBase::SetFrequency(float)
 		0x50DB10	public: void AudSoundBase::SetPriority(int)
 		0x50DB30	public: void AudSoundBase::SetPan(float,int)
 		0x50DB80	public: void AudSoundBase::SetAllPanning(float)
 		0x50DBE0	public: virtual void AudSoundBase::Update(void)
 		0x50DBF0	public: void AudSoundBase::UpdateEcho(void)
 		0x50DC20	public: void AudSoundBase::DisableEchoEffect(void)
 		0x50DC50	public: void AudSoundBase::SetEffect(int)
 		0x50DC70	public: int AudSoundBase::GetEffect(void)
 		0x50DC80	public: void AudSoundBase::DisableEffect(int)
 		0x50DCA0	public: void AudSoundBase::SetEchoEffect(void)
 		0x50DD10	private: void AudSoundBase::SetEchoEffect(int)
 		0x50DD70	public: void AudSoundBase::SetEchoAttenuation(float)
 		0x50DDB0	public: void AudSoundBase::SetDelayTime(float)
 		0x50DDF0	public: void AudSoundBase::SetRamp(float,float)
 		0x50DE00	public: void AudSoundBase::SetEchoFrequency(float,int)
 		0x50DE40	public: void AudSoundBase::SetPositionPtr(class Vector3 *)
 		0x50DE90	public: int AudSoundBase::Load(char *,int,bool)
 		0x50DFA0	private: void AudSoundBase::AutoUpdateParamsOff(int)
 		0x50DFE0	public: void AudSoundBase::SetupOneShotLayerBuffers(int,float,int)
 		0x50DFF0	public: int AudSoundBase::ReadyOneShotLayerBuf(void)
 		0x50E020	public: int AudSoundBase::AllOneShotLayersPlaying(void)
 		0x50E030	public: static unsigned int AudSoundBase::Get2DFlags(void)
 		0x50E040	public: static unsigned int AudSoundBase::GetSoft2DFlags(void)
 		0x50E050	public: static unsigned int AudSoundBase::GetFreqChange2DFlags(void)
 		0x50E060	public: static unsigned int AudSoundBase::GetSoftFreqChange2DFlags(void)
 		0x50E070	public: static unsigned int AudSoundBase::Get3DFlags(void)
 		0x50E080	public: static unsigned int AudSoundBase::GetFreqChange3DFlags(void)
 		0x50E090	public: void AudSoundBase::PlayOnce(float,float)
 		0x50E150	public: void AudSoundBase::PlayLoop(float,float)
 		0x50E1F0	public: void AudSoundBase::Stop(void)
 		0x50E230	public: void AudSoundBase::PauseResume(bool)
 		0x50E250	public: bool AudSoundBase::IsPlaying(void)
 		0x50E2C0	public: void AudSoundBase::SetSoundHandleIndex(int)
 		0x50E2D0	public: int AudSoundBase::GetSoundHandleIndex(void)
 		0x50E2E0	public: void AudSoundBase::SetPlayPosition(unsigned int)
 		0x50E2F0	public: void AudSoundBase::Enable3DMode(void)
 		0x50E300	public: void AudSoundBase::Disable3DMode(void)
 		0x50E310	public: int AudSoundBase::GetNumSoundHandles(void)
 		0x50E320	public: AudStream::AudStream(unsigned int,int,short)
 		0x50E3C0	public: virtual AudStream::~AudStream(void)
 		0x50E3D0	public: void AudStream::SetVolume(float)
 		0x50E3F0	public: bool AudStream::PlayOnce(char *)
 		0x50E4E0	public: AudMidi::AudMidi(class AudManagerBase &)
 		0x50E590	public: virtual AudMidi::~AudMidi(void)
 		0x50E610	public: void AudMidi::MidiZeroPointers(void)
 		0x50E620	public: int AudMidi::MidiLoad(char *,char *)
 		0x50E720	public: int AudMidi::MidiPlay(float,float)
 		0x50E770	public: void AudMidi::MidiRewind(void)
 		0x50E780	public: void AudMidi::MidiSetTempo(float)
 		0x50E7A0	public: void AudMidi::MidiSetVolume(float)
 		0x50E7C0	public: void AudMidi::MidiPauseResume(bool)
 		0x50E7E0	public: void AudMidi::MidiStop(void)
 		0x50E7F0	public: void AudMidi::MidiUpdate(void)
 		0x50E810	public: AudStreamingMusic::AudStreamingMusic(class AudManagerBase &)
 		0x50E850	public: virtual AudStreamingMusic::~AudStreamingMusic(void)
 		0x50E8A0	public: void AudStreamingMusic::StreamingMusicReleaseControl(void)
 		0x50E910	public: int AudStreamingMusic::StreamingMusicInit(char const *)
 		0x50EB40	public: int AudStreamingMusic::StreamingMusicPlay(int,int,bool)
 		0x50EC50	public: void AudStreamingMusic::StreamingMusicStop(void)
 		0x50EC60	public: void AudStreamingMusic::StreamingMusicUpdate(void)
 		0x50EC70	public: void AudStreamingMusic::StreamingMusicSetVolume(float)
 		0x50EC90	public: virtual void * AudSoundBase::`scalar deleting destructor'(unsigned int)
 		0x50ECC0	public: virtual void * AudStream::`scalar deleting destructor'(unsigned int)
 		0x50ECF0	public: virtual void * AudMidi::`scalar deleting destructor'(unsigned int)
 		0x50ED20	public: virtual void * AudStreamingMusic::`scalar deleting destructor'(unsigned int)
 		0x50ED50	class Stream * Aud_Stream_Open(char *)
 		0x50ED70	void Aud_Stream_Close(class Stream *)
 		0x50ED90	int Aud_Stream_Tell(class Stream *)
 		0x50EDA0	int Aud_Stream_Seek(class Stream *,int)
 		0x50EDC0	int Aud_Stream_Size(class Stream *)
 		0x50EDF0	int Aud_Stream_Read(class Stream *,void *,int)
 		0x50EE10	public: AudManagerBase::AudManagerBase(void)
 		0x50EE40	public: virtual AudManagerBase::~AudManagerBase(void)
 		0x50EED0	public: void AudManagerBase::Init(int,short,short,int)
 		0x50EF80	public: void AudManagerBase::RestartAudio(int,int,int)
 		0x50F000	public: void AudManagerBase::ShutDownAudio(void)
 		0x50F060	public: class audSoundBankHdr * AudManagerBase::LoadSoundBank(char *)
 		0x50F070	public: bool AudManagerBase::SoundFXOn(void)
 		0x50F090	public: void AudManagerBase::SetStereoFlag(int)
 		0x50F0C0	public: void AudManagerBase::SetReverbFlags(int,int)
 		0x50F0D0	public: int AudManagerBase::IsStereo(void)
 		0x50F0F0	public: void AudManagerBase::Enable(void)
 		0x50F100	public: bool AudManagerBase::IsEnabled(void)
 		0x50F120	public: void AudManagerBase::Disable(void)
 		0x50F130	public: virtual void AudManagerBase::Update(void)
 		0x50F1A0	public: virtual void AudManagerBase::UpdatePaused(void)
 		0x50F1C0	public: float AudManagerBase::GetMasterSFXVolume(void)
 		0x50F1E0	public: void AudManagerBase::StopAllSounds(void)
 		0x50F230	public: float AudManagerBase::RandomizeNumber(float)
 		0x50F290	public: float AudManagerBase::RandomizeNumber(float,float)
 		0x50F300	public: class audManager * AudManagerBase::GetAgeAudioManager(void)
 		0x50F310	public: void AudManagerBase::SetReverb(int)
 		0x50F330	public: virtual void * AudManagerBase::`scalar deleting destructor'(unsigned int)
 		0x50F360	public: Aud3DObjectManager::Aud3DObjectManager(int)
 		0x50F440	public: virtual Aud3DObjectManager::~Aud3DObjectManager(void)
 		0x50F650	public: void Aud3DObjectManager::InitAmbObjContainer(char *)
 		0x50F6E0	public: int Aud3DObjectManager::Add(class Aud3DObject *)
 		0x50F760	public: void Aud3DObjectManager::Remove(class Aud3DObject *,int)
 		0x50F790	public: int Aud3DObjectManager::FindGreatestDistance(class Aud3DObject *)
 		0x50F8A0	public: int Aud3DObjectManager::FindUnusedSlot(void)
 		0x50F8D0	public: void Aud3DObjectManager::Process3D(bool)
 		0x50F910	public: void Aud3DObjectManager::Update(float)
 		0x50F9C0	public: void Aud3DObjectManager::EchoOn(float)
 		0x50F9E0	public: void Aud3DObjectManager::EchoOff(void)
 		0x50F9F0	public: class AudSoundBase * Aud3DObjectManager::GetSample(int,int)
 		0x50FA20	public: void Aud3DObjectManager::SetNumScreenSplits(int)
 		0x50FAB0	private: char * Aud3DObjectManager::CatName(char *,int,int)
 		0x50FCB0	public: int Aud3DObjectManager::AllocateSample(char *,unsigned long)
 		0x50FE20	public: int Aud3DObjectManager::AllocateSample(char *,int,unsigned long)
 		0x50FF90	public: class Aud3DSampleWrapper * Aud3DObjectManager::GetSampleWrapper(int)
 		0x50FFB0	public: int Aud3DObjectManager::QueueInCopVoice(float)
 		0x50FFC0	public: int Aud3DObjectManager::PlayCopVoice(void)
 		0x50FFD0	public: int Aud3DObjectManager::GetClosestCop(void)
 		0x50FFE0	public: class Matrix34 * * Aud3DObjectManager::GetLeftHeadPtrPtr(void)
 		0x510000	public: class Matrix34 * * Aud3DObjectManager::GetRightHeadPtrPtr(void)
 		0x510020	public: void Aud3DObjectManager::SetLeftHeadPtr(class Matrix34 *,int)
 		0x510040	public: void Aud3DObjectManager::SetRightHeadPtr(class Matrix34 *,int)
 		0x510060	public: virtual void * Aud3DObjectManager::`scalar deleting destructor'(unsigned int)
 		0x510090	public: AudSpeech::AudSpeech(bool)
 		0x510120	public: virtual AudSpeech::~AudSpeech(void)
 		0x5101D0	public: void AudSpeech::SetSubPath(char *)
 		0x510220	public: void AudSpeech::SetExtension(char *)
 		0x510270	public: void AudSpeech::AllocateSpeechData(char *,float,float)
 		0x510350	public: void AudSpeech::AllocateQueuePlayData(void)
 		0x5103F0	private: void AudSpeech::PutInQueue(int,int,float)
 		0x510450	public: void AudSpeech::Play(int,float)
 		0x510480	public: void AudSpeech::SetVolume(float)
 		0x5104B0	private: void AudSpeech::SetStreamVolume(float)
 		0x5104D0	private: void AudSpeech::SetOneShotVolume(float)
 		0x510510	private: void AudSpeech::PlayStream(int,float)
 		0x510570	private: void AudSpeech::PlayOneShot(int,float)
 		0x5105E0	public: bool AudSpeech::IsPlaying(void)
 		0x510600	public: void AudSpeech::Play(int,int,float)
 		0x510640	private: void AudSpeech::PlayStream(int,int,float)
 		0x5106B0	private: void AudSpeech::PlayOneShot(int,int,float)
 		0x510720	public: void AudSpeech::Update(void)
 		0x5107F0	private: void AudSpeech::EmptyQueue(void)
 		0x510840	public: void AudSpeech::Stop(void)
 		0x510890	public: int AudSpeech::GetCatAddValue(int)
 		0x5108B0	public: int AudSpeech::GetEndSufixNumber(int)
 		0x5108D0	public: AudCreatureContainer::AudCreatureContainer(void)
 		0x510900	public: virtual AudCreatureContainer::~AudCreatureContainer(void)
 		0x510910	public: bool AudCreatureContainer::IsPlaying(void)
 		0x510920	public: void AudCreatureContainer::Init(char *,class Vector3 *)
 		0x510950	public: virtual void AudCreatureContainer::Update(void)
 		0x510980	public: void AudCreatureContainer::Reset(void)
 		0x5109A0	public: virtual void AudCreatureContainer::AssignSounds(void)
 		0x5109E0	public: virtual void AudCreatureContainer::UnAssignSounds(int)
 		0x510A20	public: virtual void AudCreatureContainer::UpdateAudio(void)
 		0x510A80	public: int AudCreatureContainer::UpdateAudio(float)
 		0x510B10	public: static void AudCreatureContainer::InitStatics(void)
 		0x510B30	public: static void AudCreatureContainer::DeallocateStatics(void)
 		0x510BF0	public: static void AudCreatureContainer::UpdateStatics(float)
 		0x510C20	private: static void AudCreatureContainer::UpdateVoices(int,float)
 		0x510C60	public: void AudCreatureContainer::EchoOn(void)
 		0x510C90	public: void AudCreatureContainer::EchoOff(void)
 		0x510CB0	private: void AudCreatureContainer::UpdateEcho(void)
 		0x510CC0	public: void AudCreatureContainer::PlayImpactReaction(float)
 		0x510CF0	public: void AudCreatureContainer::PlayAvoidanceReaction(float)
 		0x510D20	public: bool AudCreatureContainer::LoadVoices(char *,char *)
 		0x510F50	public: static void AudCreatureContainer::LoadNumFileChoices(char *,int *)
 		0x511130	public: AudImpact::AudImpact(void)
 		0x511160	public: AudImpact::AudImpact(class AudImpact *)
 		0x511270	public: virtual AudImpact::~AudImpact(void)
 		0x5112D0	public: static void AudImpact::SetSecondsElapsed(float)
 		0x5112E0	public: static float AudImpact::GetSecondsElapsed(void)
 		0x5112F0	public: class AudImpactData * AudImpact::GetAudImpactDataPtr(int)
 		0x511370	public: static int AudImpact::Load(class AudImpact * *,char *,char *,int *)
 		0x511460	public: static void AudImpact::AddToHash(char *,int)
 		0x5114A0	private: int AudImpact::ReadCSV(class Stream *)
 		0x5117F0	public: void AudImpact::AssignSounds(int)
 		0x511820	public: void AudImpact::UnAssignSounds(void)
 		0x511840	public: void AudImpact::Update(void)
 		0x511860	public: void AudImpact::Play(float,int)
 		0x511880	public: void AudImpact::Play(int,float)
 		0x5118D0	public: void AudImpact::Set3D(bool,float)
 		0x5118F0	public: void AudImpact::SetPan(float)
 		0x511950	public: void AudImpact::UpdateAttenuation(float,float)
 		0x511AB0	public: Aud3DObject::Aud3DObject(void)
 		0x511B20	public: virtual Aud3DObject::~Aud3DObject(void)
 		0x511B80	public: void Aud3DObject::SetPositionPtr(class Vector3 *)
 		0x511BB0	public: void Aud3DObject::Reset(void)
 		0x511C10	public: void Aud3DObject::CalcDistToClosestHeads2(void)
 		0x511E10	private: float Aud3DObject::CalcDistToClosestHead2(class Matrix34 * *,class Vector3 *,int)
 		0x511E90	private: float Aud3DObject::CalcDistToHead2(class Matrix34 *,class Vector3 *)
 		0x511ED0	private: float Aud3DObject::CalcPercentToMaxDist2(float)
 		0x511F30	public: void Aud3DObject::CalcMultiPlayerPan(void)
 		0x511F40	public: void Aud3DObject::CalcSinglePlayerPan(void)
 		0x512000	public: float Aud3DObject::CalculateDoppler(float)
 		0x512040	public: class Vector3 * Aud3DObject::GetLeftPositionPtr(void)
 		0x512050	public: class Vector3 * Aud3DObject::GetRightPositionPtr(void)
 		0x512060	public: void Aud3DObject::SetDropOffs(float,float)
 		0x512090	public: bool Aud3DObject::PastMaxDistance(void)
 		0x512130	public: bool Aud3DObject::WithinMaxDistance(void)
 		0x5121C0	public: bool Aud3DObject::WithinMaxDistance(float)
 		0x512200	public: float Aud3DObject::GetDistToClosestHead2(void)
 		0x512230	public: void Aud3DObject::AddTo3DMgr(void)
 		0x512250	public: void Aud3DObject::RemoveFrom3DMgr(void)
 		0x512280	public: float Aud3DObject::CalculateAttenuation(void)
 		0x5122C0	public: float Aud3DObject::CalculatePan(void)
 		0x5122F0	public: virtual void Aud3DObject::AssignSounds(void)
 		0x512300	public: virtual void Aud3DObject::UnAssignSounds(int)
 		0x512310	public: virtual void Aud3DObject::UpdateAudio(void)
 		0x512320	public: void Aud3DObject::Set3D(bool)
 		0x512360	public: virtual void Aud3DObject::SetNon3DParams(void)
 		0x512370	public: virtual void Aud3DObject::Set3DParams(void)
 		0x512380	public: int Aud3DObject::GetPriority(void)
 		0x512390	public: virtual void Aud3DObject::Update(void)
 		0x5123D0	public: void Aud3DObject::UpdateNonVirtual(void)
 		0x512400	public: bool Aud3DObject::ReadVectorPoints(class Stream *)
 		0x512550	private: void Aud3DObject::SetClosestPositionPtr(void)
 		0x5125A0	private: class Vector3 * Aud3DObject::GetClosestPositionPtr(class Matrix34 * *,int)
 		0x512620	private: float Aud3DObject::CalcPseudoDistToClosestHead(class Matrix34 * *,class Vector3 *,int)
 		0x5126A0	private: float Aud3DObject::CalcPseudoDistToHead(class Matrix34 *,class Vector3 *)
 		0x512700	public: AudCreature::AudCreature(void)
 		0x512710	public: AudCreature::AudCreature(class AudCreature *)
 		0x512840	public: AudCreature::~AudCreature(void)
 		0x5128C0	public: void AudCreature::SetAud3DObjectPtr(class Aud3DObject *)
 		0x512900	public: void AudCreature::PlayAvoidance(float)
 		0x512940	public: bool AudCreature::IsPlaying(void)
 		0x512990	public: void AudCreature::PlayImpact(float)
 		0x5129B0	public: void AudCreature::UpdateAttenuation(float,float,float)
 		0x512A60	public: static int AudCreature::Load(class AudCreature * *,char *,char *,int *)
 		0x512B00	public: static void AudCreature::AddToHash(char *,int)
 		0x512B20	private: int AudCreature::ReadCSV(class Stream *)
 		0x512D90	public: void AudCreature::AssignSounds(int)
 		0x512DD0	public: void AudCreature::UnAssignSounds(void)
 		0x512E10	public: void AudCreature::EchoOn(float)
 		0x512E50	public: void AudCreature::EchoOff(void)
 		0x512E90	public: void AudCreature::Update(float)
 		0x512ED0	public: void AudCreature::UpdateEcho(void)
 		0x512F10	public: AudCreatureImpact::AudCreatureImpact(void)
 		0x512F40	public: AudCreatureImpact::AudCreatureImpact(class AudCreatureImpact *)
 		0x513030	public: AudCreatureImpact::~AudCreatureImpact(void)
 		0x513090	public: void AudCreatureImpact::SetAud3DObjectPtr(class Aud3DObject *)
 		0x5130A0	public: bool AudCreatureImpact::SamplePlaying(void)
 		0x5130C0	public: int AudCreatureImpact::ParseCSVBuffer(class Stream *)
 		0x5132D0	public: void AudCreatureImpact::AssignSounds(int)
 		0x513320	public: void AudCreatureImpact::UnAssignSounds(void)
 		0x513350	public: void AudCreatureImpact::QueuePlay(float)
 		0x5133D0	private: void AudCreatureImpact::Play(void)
 		0x513460	public: void AudCreatureImpact::UpdateAttenuation(float,float)
 		0x5134D0	public: void AudCreatureImpact::EchoOn(float)
 		0x513530	public: void AudCreatureImpact::EchoOff(void)
 		0x513560	public: void AudCreatureImpact::UpdateEcho(void)
 		0x513590	public: void AudCreatureImpact::Update(void)
 		0x5135D0	public: static void AudCreatureImpact::UpdateStatics(void)
 		0x513710	public: Aud3DAmbObjContainer::Aud3DAmbObjContainer(void)
 		0x513720	public: Aud3DAmbObjContainer::~Aud3DAmbObjContainer(void)
 		0x513780	private: bool Aud3DAmbObjContainer::FileValid(char *)
 		0x5137C0	public: bool Aud3DAmbObjContainer::Init(char *)
 		0x5138A0	private: void Aud3DAmbObjContainer::CreateAmbientObject(char *)
 		0x513970	public: void Aud3DAmbObjContainer::Update(float)
 		0x5139A0	public: Aud3DSampleWrapper::Aud3DSampleWrapper(char *,int,unsigned long)
 		0x513AE0	public: Aud3DSampleWrapper::Aud3DSampleWrapper(int,int,unsigned long)
 		0x513BB0	public: Aud3DSampleWrapper::~Aud3DSampleWrapper(void)
 		0x513C20	public: void Aud3DSampleWrapper::SetSampleName(char *)
 		0x513C40	public: void Aud3DSampleWrapper::Load(char *,int)
 		0x513CA0	public: class AudSoundBase * Aud3DSampleWrapper::GetSoundPtr(short)
 		0x513CC0	public: void Aud3DSampleWrapper::Update(void)
 		0x513CF0	public: AudSpeechData::AudSpeechData(char *,float,float,bool,char *,char *)
 		0x513DB0	public: AudSpeechData::~AudSpeechData(void)
 		0x513E20	private: void AudSpeechData::LoadOneShots(char *,char *)
 		0x513F70	public: void AudSpeechData::SetVolume(float)
 		0x513FB0	public: char * AudSpeechData::GetName(int)
 		0x513FF0	public: class AudSoundBase * AudSpeechData::GetOneShot(int)
 		0x514010	public: char * AudSpeechData::GetRandomName(void)
 		0x5140B0	public: class AudSoundBase * AudSpeechData::GetRandomOneShot(void)
 		0x514120	public: AudImpactData::AudImpactData(void)
 		0x514130	public: AudImpactData::AudImpactData(class AudImpactData *)
 		0x514180	public: virtual AudImpactData::~AudImpactData(void)
 		0x5141A0	public: bool AudImpactData::ReadCSV(class Stream *,int)
 		0x5143A0	public: void AudImpactData::AssignSounds(int)
 		0x514410	public: void AudImpactData::UnAssignSounds(void)
 		0x514430	public: void AudImpactData::UpdateAttenuation(float,float)
 		0x514470	private: void AudImpactData::UpdateAttenuation(struct tagImpactSampleWrapper *,float,float)
 		0x5144C0	public: void AudImpactData::Play(float)
 		0x514520	private: void AudImpactData::PlaySample(struct tagImpactSampleWrapper *,float)
 		0x5145A0	public: void AudImpactData::Play(float,float,float)
 		0x514610	private: void AudImpactData::PlaySample(struct tagImpactSampleWrapper *,float,float,float)
 		0x5146B0	public: void AudImpactData::SetPan(float)
 		0x514810	public: AudCreatureAvoid::AudCreatureAvoid(void)
 		0x514850	public: AudCreatureAvoid::AudCreatureAvoid(class AudCreatureAvoid *)
 		0x514960	public: AudCreatureAvoid::~AudCreatureAvoid(void)
 		0x5149C0	public: int AudCreatureAvoid::ParseCSVBuffer(class Stream *)
 		0x514BF0	public: void AudCreatureAvoid::AssignSounds(int)
 		0x514C40	public: void AudCreatureAvoid::UnAssignSounds(void)
 		0x514C70	private: bool AudCreatureAvoid::InSpeedRange(float)
 		0x514CA0	public: void AudCreatureAvoid::SetAud3DObjectPtr(class Aud3DObject *)
 		0x514CB0	public: void AudCreatureAvoid::QueuePlay(void)
 		0x514D10	public: bool AudCreatureAvoid::SamplePlaying(void)
 		0x514D30	private: void AudCreatureAvoid::Play(void)
 		0x514DA0	public: void AudCreatureAvoid::UpdateAttenuation(float,float)
 		0x514E10	public: void AudCreatureAvoid::EchoOn(float)
 		0x514E70	public: void AudCreatureAvoid::EchoOff(void)
 		0x514EA0	public: void AudCreatureAvoid::UpdateEcho(void)
 		0x514ED0	public: void AudCreatureAvoid::Update(float)
 		0x514F50	public: bool AudCreatureAvoid::IsEligible(void)
 		0x5150A0	public: Aud3DAmbientObject::Aud3DAmbientObject(void)
 		0x5150E0	public: virtual Aud3DAmbientObject::~Aud3DAmbientObject(void)
 		0x515180	public: void Aud3DAmbientObject::Init(class Vector3 *,char *)
 		0x5151B0	public: void Aud3DAmbientObject::Reset(void)
 		0x5151C0	public: virtual void Aud3DAmbientObject::UpdateAudio(void)
 		0x515250	public: int Aud3DAmbientObject::UpdateAudio(float)
 		0x5152B0	private: void Aud3DAmbientObject::UpdateSoundData(void)
 		0x515350	public: void Aud3DAmbientObject::UpdateDoppler(struct tagAud3DAmbientSoundData *)
 		0x5153B0	private: void Aud3DAmbientObject::UpdateLoop(struct tagAud3DAmbientSoundData *)
 		0x515400	private: void Aud3DAmbientObject::UpdateOneShot(struct tagAud3DAmbientSoundData *)
 		0x515460	private: void Aud3DAmbientObject::PendOneShot(struct tagAud3DAmbientSoundData *)
 		0x5154B0	public: void Aud3DAmbientObject::PlayOneShot(int)
 		0x5154D0	private: void Aud3DAmbientObject::PlayOneShot(struct tagAud3DAmbientSoundData *)
 		0x5155A0	public: void Aud3DAmbientObject::ActivateSound(int)
 		0x5155C0	public: void Aud3DAmbientObject::DeactivateSound(int)
 		0x515600	public: struct tagAud3DAmbientSoundData * Aud3DAmbientObject::GetSoundDataPtr(int)
 		0x515610	public: int Aud3DAmbientObject::GetSoundIndex(char *)
 		0x515690	public: virtual void Aud3DAmbientObject::AssignSounds(void)
 		0x5156A0	private: void Aud3DAmbientObject::AssignSounds(struct tagAud3DAmbientSoundData * *,int)
 		0x5156E0	public: virtual void Aud3DAmbientObject::UnAssignSounds(int)
 		0x515710	private: void Aud3DAmbientObject::UnAssignSounds(struct tagAud3DAmbientSoundData * *,int)
 		0x515750	public: void Aud3DAmbientObject::Load(char *)
 		0x515870	private: bool Aud3DAmbientObject::ReadSoundData(class Stream *)
 		0x515A60	private: void Aud3DAmbientObject::SetSoundData(struct tagAud3DAmbientSoundData *,struct tagAud3DAmbientSoundData *,char *)
 		0x515AD0	private: void Aud3DAmbientObject::EchoOn(void)
 		0x515AF0	private: void Aud3DAmbientObject::EchoOn(struct tagAud3DAmbientSoundData * *,int)
 		0x515B50	private: void Aud3DAmbientObject::EchoOff(void)
 		0x515B70	private: void Aud3DAmbientObject::EchoOff(struct tagAud3DAmbientSoundData * *,int)
 		0x515BA0	private: void Aud3DAmbientObject::UpdateEcho(void)
 		0x515BB0	private: void Aud3DAmbientObject::UpdateEcho(struct tagAud3DAmbientSoundData * *,int)
 		0x515BE0	public: void Aud3DAmbientObject::Update(float)
 		0x515D40	public: DMusicObject::DMusicObject(int)
 		0x515DF0	public: DMusicObject::~DMusicObject(void)
 		0x515F00	public: void DMusicObject::CleanUpSegmentWrappers(void)
 		0x515F60	public: int DMusicObject::Init(struct IDirectSound *,unsigned long,int,unsigned long,unsigned long)
 		0x516050	private: int DMusicObject::InitPerformance(struct IDirectSound *)
 		0x516120	private: int DMusicObject::InitNotificationThread(void)
 		0x516220	private: int DMusicObject::InitLoader(void)
 		0x5162B0	public: int DMusicObject::IsPlaying(void)
 		0x5162D0	public: void DMusicObject::HandleNotifications(void)
 		0x516300	private: int DMusicObject::InitPort(struct IDirectSound *,unsigned long,int,unsigned long,unsigned long)
 		0x5164B0	private: int DMusicObject::AssignPChannelBlocks(unsigned long)
 		0x516510	public: int DMusicObject::FindBestPort(struct _DMUS_PORTCAPS &)
 		0x516520	private: int DMusicObject::RatePort(struct _DMUS_PORTCAPS &)
 		0x516530	public: int DMusicObject::GetNumPorts(void)
 		0x516540	public: int DMusicObject::FindMSSoftWareSynth(struct _DMUS_PORTCAPS &)
 		0x516610	public: int DMusicObject::SetSearchDirectory(char *)
 		0x516680	public: int DMusicObject::ScanDirectory(void)
 		0x516750	public: int DMusicObject::OpenSegmentFile(char *,int,bool)
 		0x516860	public: int DMusicObject::PlaySegment(unsigned long)
 		0x5168A0	public: int DMusicObject::PlayMotif(int,unsigned long)
 		0x516900	public: int DMusicObject::StopSegment(int)
 		0x516970	public: int DMusicObject::LoadMotif(char *,char *,int)
 		0x516BB0	public: int DMusicObject::LoadBand(char *,int,int)
 		0x516CD0	public: void DMusicObject::AllocateMotifs(int)
 		0x516D60	public: int DMusicObject::PlayBand(int,int)
 		0x516DE0	public: int DMusicObject::CreateComposer(void)
 		0x516E20	public: int DMusicObject::SegmentSwitch(int)
 		0x516E90	public: int DMusicObject::SegmentSwitch(int,unsigned short,unsigned long)
 		0x516FB0	public: int DMusicObject::ScaleMasterVolume(long)
 		0x516FF0	private: int DMusicObject::SetGrooveLevel(unsigned char,unsigned char)
 		0x517020	public: int DMusicObject::ScaleMasterTempo(float)
 		0x517060	unsigned long __stdcall ThreadProc(void *)
 		0x5170A0	public: int DMusicObject::Activate(int)
 		0x5170E0	public: class DMusicWaveBuffer * DMusicObject::GetDMusicWaveBuffer(void)
 		0x5170F0	void ErrorDisplay(char *,char *,long)
 		0x517390	public: void * SegmentWrapper::`vector deleting destructor'(unsigned int)
 		0x5173F0	public: DMusicManager::DMusicManager(void)
 		0x517400	public: DMusicManager::~DMusicManager(void)
 		0x517420	public: int DMusicManager::Init(struct IDirectSound *,int,unsigned long,int,unsigned long,unsigned long)
 		0x5174B0	public: void DMusicManager::Activate(int)
 		0x5174D0	public: class DMusicObject * DMusicManager::GetDMusicObjectPtr(void)
 		0x5174E0	public: void DMusicManager::Update(void)
 		0x5174F0	public: void DMusicManager::SetVolume(float)
 		0x517520	public: float DMusicManager::GetVolume(void)
 		0x517540	public: void DMusicManager::SetPan(float)
 		0x517570	public: static void SegmentWrapper::SetPerformancePtr(struct IDirectMusicPerformance *)
 		0x517580	public: static void SegmentWrapper::SetLoaderPtr(struct IDirectMusicLoader *)
 		0x517590	public: SegmentWrapper::SegmentWrapper(void)
 		0x5175B0	public: SegmentWrapper::~SegmentWrapper(void)
 		0x5175C0	public: bool SegmentWrapper::OpenSegmentFile(char *,bool)
 		0x517750	public: bool SegmentWrapper::LoadSegmentBands(void)
 		0x5177F0	public: bool SegmentWrapper::UnloadSegmentBands(void)
 		0x517890	public: bool SegmentWrapper::Stop(void)
 		0x5178C0	public: bool SegmentWrapper::LoadBand(char *)
 		0x5179A0	public: bool SegmentWrapper::PlayBand(void)
 		0x517A00	public: bool SegmentWrapper::IsPlaying(void)
 		0x517A40	public: bool SegmentWrapper::Play(unsigned long,unsigned long)
 		0x517AE0	public: bool SegmentWrapper::SetGrooveLevel(unsigned char,unsigned char)
 		0x517B40	public: void SegmentWrapper::CleanUp(void)
 		0x517C00	void setUnicodeMode(void)
 		0x517C40	public: CLoader::CLoader(void)
 		0x517C70	public: CLoader::~CLoader(void)
 		0x517CC0	public: long CLoader::Init(void)
 		0x517E10	public: virtual long __stdcall CLoader::QueryInterface(struct _GUID const &,void * *)
 		0x517E70	public: virtual unsigned long __stdcall CLoader::AddRef(void)
 		0x517E90	public: unsigned long CLoader::AddRefP(void)
 		0x517EA0	public: virtual unsigned long __stdcall CLoader::Release(void)
 		0x517F00	public: unsigned long CLoader::ReleaseP(void)
 		0x517F40	public: virtual long __stdcall CLoader::GetObjectA(struct _DMUS_OBJECTDESC *,struct _GUID const &,void * *)
 		0x5182A0	private: long CLoader::LoadFromFile(struct _DMUS_OBJECTDESC *,struct IDirectMusicObject * *)
 		0x5183F0	private: long CLoader::LoadFromMemory(struct _DMUS_OBJECTDESC *,struct IDirectMusicObject * *)
 		0x5184E0	public: virtual long __stdcall CLoader::SetObject(struct _DMUS_OBJECTDESC *)
 		0x518510	public: virtual long __stdcall CLoader::SetSearchDirectory(struct _GUID const &,unsigned short *,int)
 		0x518530	public: virtual long __stdcall CLoader::ScanDirectory(struct _GUID const &,unsigned short *,unsigned short *)
 		0x518540	public: virtual long __stdcall CLoader::CacheObject(struct IDirectMusicObject *)
 		0x518550	public: virtual long __stdcall CLoader::ReleaseObject(struct IDirectMusicObject *)
 		0x518560	public: virtual long __stdcall CLoader::ClearCache(struct _GUID const &)
 		0x518570	public: virtual long __stdcall CLoader::EnableCache(struct _GUID const &,int)
 		0x518580	public: virtual long __stdcall CLoader::EnumObject(struct _GUID const &,unsigned long,struct _DMUS_OBJECTDESC *)
 		0x518590	public: void CLoader::AddCFileStreamToList(class CFileStream *)
 		0x5185E0	public: void CLoader::DestroyCFileStreamList(void)
 		0x518740	public: DMusicWaveBuffer::DMusicWaveBuffer(void)
 		0x518760	public: DMusicWaveBuffer::~DMusicWaveBuffer(void)
 		0x518770	public: int DMusicWaveBuffer::Create(struct IDirectMusicPort *,struct IDirectSound *)
 		0x518930	public: void DMusicWaveBuffer::SetVolume(float)
 		0x5189E0	public: void DMusicWaveBuffer::SetPan(float)
 		0x518A40	public: CFileStream::CFileStream(class CLoader *)
 		0x518A80	public: CFileStream::~CFileStream(void)
 		0x518AB0	public: long CFileStream::Open(unsigned short *,unsigned long)
 		0x518B80	public: long CFileStream::Close(void)
 		0x518BA0	public: virtual long __stdcall CFileStream::QueryInterface(struct _GUID const &,void * *)
 		0x518C40	public: virtual long __stdcall CFileStream::GetLoader(struct IDirectMusicLoader * *)
 		0x518C80	public: virtual unsigned long __stdcall CFileStream::AddRef(void)
 		0x518CA0	public: virtual unsigned long __stdcall CFileStream::Release(void)
 		0x518CE0	public: virtual long __stdcall CFileStream::Read(void *,unsigned long,unsigned long *)
 		0x518D20	public: virtual long __stdcall CFileStream::Write(void const *,unsigned long,unsigned long *)
 		0x518D60	public: virtual long __stdcall CFileStream::Seek(union _LARGE_INTEGER,unsigned long,union _ULARGE_INTEGER *)
 		0x518DD0	public: virtual long __stdcall CFileStream::SetSize(union _ULARGE_INTEGER)
 		0x518DE0	public: virtual long __stdcall CFileStream::CopyTo(struct IStream *,union _ULARGE_INTEGER,union _ULARGE_INTEGER *,union _ULARGE_INTEGER *)
 		0x518DF0	public: virtual long __stdcall CFileStream::Commit(unsigned long)
 		0x518E00	public: virtual long __stdcall CFileStream::Revert(void)
 		0x518E10	public: virtual long __stdcall CFileStream::LockRegion(union _ULARGE_INTEGER,union _ULARGE_INTEGER,unsigned long)
 		0x518E20	public: virtual long __stdcall CFileStream::UnlockRegion(union _ULARGE_INTEGER,union _ULARGE_INTEGER,unsigned long)
 		0x518E30	public: virtual long __stdcall CFileStream::Stat(struct tagSTATSTG *,unsigned long)
 		0x518E40	public: virtual long __stdcall CFileStream::Clone(struct IStream * *)
 		0x518E50	public: class CFileStream * CFileStream::GetNextPtr(void)
 		0x518E60	public: void CFileStream::SetNextPtr(class CFileStream *)
 		0x518E70	[thunk]:public: virtual long __stdcall CFileStream::QueryInterface`adjustor{4}' (struct _GUID const &,void * *)
 		0x518E80	[thunk]:public: virtual unsigned long __stdcall CFileStream::AddRef`adjustor{4}' (void)
 		0x518E90	[thunk]:public: virtual unsigned long __stdcall CFileStream::Release`adjustor{4}' (void)
 		0x518EA0	public: CMemStream::CMemStream(class CLoader *)
 		0x518EF0	public: CMemStream::~CMemStream(void)
 		0x518F20	public: long CMemStream::Open(unsigned char *,__int64)
 		0x518F80	public: long CMemStream::Close(void)
 		0x518F90	public: virtual long __stdcall CMemStream::QueryInterface(struct _GUID const &,void * *)
 		0x519030	public: virtual long __stdcall CMemStream::GetLoader(struct IDirectMusicLoader * *)
 		0x519070	public: virtual unsigned long __stdcall CMemStream::AddRef(void)
 		0x519090	public: virtual unsigned long __stdcall CMemStream::Release(void)
 		0x5190D0	public: virtual long __stdcall CMemStream::Read(void *,unsigned long,unsigned long *)
 		0x519150	public: virtual long __stdcall CMemStream::Write(void const *,unsigned long,unsigned long *)
 		0x519160	public: virtual long __stdcall CMemStream::Seek(union _LARGE_INTEGER,unsigned long,union _ULARGE_INTEGER *)
 		0x5191E0	public: virtual long __stdcall CMemStream::SetSize(union _ULARGE_INTEGER)
 		0x5191F0	public: virtual long __stdcall CMemStream::CopyTo(struct IStream *,union _ULARGE_INTEGER,union _ULARGE_INTEGER *,union _ULARGE_INTEGER *)
 		0x519200	public: virtual long __stdcall CMemStream::Commit(unsigned long)
 		0x519210	public: virtual long __stdcall CMemStream::Revert(void)
 		0x519220	public: virtual long __stdcall CMemStream::LockRegion(union _ULARGE_INTEGER,union _ULARGE_INTEGER,unsigned long)
 		0x519230	public: virtual long __stdcall CMemStream::UnlockRegion(union _ULARGE_INTEGER,union _ULARGE_INTEGER,unsigned long)
 		0x519240	public: virtual long __stdcall CMemStream::Stat(struct tagSTATSTG *,unsigned long)
 		0x519250	public: virtual long __stdcall CMemStream::Clone(struct IStream * *)
 		0x519260	[thunk]:public: virtual long __stdcall CMemStream::QueryInterface`adjustor{4}' (struct _GUID const &,void * *)
 		0x519270	[thunk]:public: virtual unsigned long __stdcall CMemStream::AddRef`adjustor{4}' (void)
 		0x519280	[thunk]:public: virtual unsigned long __stdcall CMemStream::Release`adjustor{4}' (void)
 		0x519290	public: AudManager::AudManager(void)
 		0x5192D0	public: virtual AudManager::~AudManager(void)
 		0x519350	public: void AudManager::Init(int,int,int,char *,short,short)
 		0x519470	public: bool AudManager::MinInstall(void)
 		0x5194F0	public: void AudManager::InitSpeech(int,int,char *)
 		0x519570	public: class mmSpeechContainer * AudManager::GetSpeechContainerPtr(void)
 		0x519580	public: class mmRaceSpeech * AudManager::GetRaceSpeechPtr(void)
 		0x5195A0	public: class mmCCSpeech * AudManager::GetCCSpeechPtr(void)
 		0x5195C0	public: class mmCCSpeech * AudManager::GetCNRSpeechPtr(void)
 		0x5195E0	public: short AudManager::SharingSamples(void)
 		0x5195F0	public: void AudManager::SetSampleSharing(short)
 		0x519610	public: void AudManager::AssignWaveBalance(float)
 		0x519630	public: unsigned long AudManager::GetSamplesPerSecond(void)
 		0x519640	public: void AudManager::SetBitDepthAndSampleRate(int,unsigned long)
 		0x5196D0	public: bool AudManager::DeviceValid(void)
 		0x5196F0	public: char * * AudManager::GetDeviceNames(void)
 		0x519710	public: int AudManager::GetNumDevices(void)
 		0x519730	public: char * AudManager::GetActiveDeviceName(void)
 		0x519750	public: short AudManager::Supports16Bit(void)
 		0x519770	public: unsigned long AudManager::GetMaxBitDepth(void)
 		0x519780	public: unsigned long AudManager::GetNum3DHalBufs(void)
 		0x519790	public: class MixerCTL * AudManager::GetMixerPtr(void)
 		0x5197D0	public: void AudManager::AssignWaveVolume(float)
 		0x519830	public: void AudManager::SetAudHeadPtr(class AudHead *)
 		0x519850	public: void AudManager::Enable(char *,short,short)
 		0x519860	public: void AudManager::Disable(short,short)
 		0x519870	public: void AudManager::SetNumChannels(int)
 		0x519880	public: void AudManager::AssignCDBalance(float)
 		0x5198A0	public: bool AudManager::CDIsEnabled(void)
 		0x5198C0	public: bool AudManager::EnableCD(void)
 		0x5198F0	public: bool AudManager::CDMusicOn(void)
 		0x519900	public: bool AudManager::CDIsPlaying(void)
 		0x519920	public: int AudManager::GetCDTrackNum(void)
 		0x519940	public: void AudManager::StopCD(void)
 		0x519960	public: int AudManager::PlayCDTrack(int,int)
 		0x519990	public: int AudManager::PlayCDTrack(int,unsigned char,unsigned char,unsigned char,int)
 		0x5199D0	public: unsigned long AudManager::GetCDPosition(unsigned char *,unsigned char *,unsigned char *,unsigned char *)
 		0x519A10	public: int AudManager::GetNumCDTracks(void)
 		0x519A30	public: void AudManager::AssignCDVolume(float)
 		0x519A50	public: unsigned char AudManager::CheckCDFile(char *)
 		0x519B10	public: void AudManager::SetCDPlayMode(unsigned char)
 		0x519B30	public: void AudManager::SetHwnd(struct HWND__ *)
 		0x519B50	void AudMinimizeApp(void)
 		0x519B90	void AudRestoreApp(void)
 		0x519BD0	public: unsigned int AudManager::EAXEnabled(void)
 		0x519BE0	public: unsigned int AudManager::DSound3DEnabled(void)
 		0x519BF0	private: unsigned int AudManager::CreateListenerSoundObj(void)
 		0x519C00	private: class CReverb * AudManager::GetListenerEAXObj(void)
 		0x519C10	public: int AudManager::SetEAXPreset(unsigned long,float,float,float)
 		0x519C20	public: int AudManager::SetEAXPreset(struct EAX_REVERBPROPERTIES *)
 		0x519C30	public: void AudManager::GetEAXAll(struct EAX_REVERBPROPERTIES *)
 		0x519C40	public: int AudManager::SetEAXEnvironmet(unsigned long)
 		0x519C50	public: unsigned long AudManager::GetEAXEnvironmet(void)
 		0x519C60	public: int AudManager::SetEAXReverbVolume(float)
 		0x519C70	public: float AudManager::GetEAXReverbVolume(void)
 		0x519C80	public: int AudManager::SetEAXDecayTime(float)
 		0x519C90	public: float AudManager::GetEAXDecayTime(void)
 		0x519CA0	public: int AudManager::SetEAXDamping(float)
 		0x519CB0	public: float AudManager::GetEAXDamping(void)
 		0x519CC0	public: struct IDirectSound * AudManager::GetIDirectSoundInterfacePtr(void)
 		0x519CE0	public: float AudManager::Log(float,float)
 		0x519D00	public: virtual void AudManager::Update(void)
 		0x519E80	public: virtual void * AudManager::`scalar deleting destructor'(unsigned int)
 		0x519EB0	public: MMDMusicManager::MMDMusicManager(void)
 		0x519EE0	public: MMDMusicManager::~MMDMusicManager(void)
 		0x519F60	public: void MMDMusicManager::Init(int,unsigned long)
 		0x519FE0	public: void MMDMusicManager::Update(void)
 		0x519FF0	public: void MMDMusicManager::UpdateSeconds(void)
 		0x51A020	public: void MMDMusicManager::UpdateAmbientSFX(void)
 		0x51A070	public: void MMDMusicManager::UpdateMusic(float,int,bool)
 		0x51A0F0	public: void MMDMusicManager::UpdateSpeedEvents(void)
 		0x51A170	public: void MMDMusicManager::CreateSpeedRanges(int)
 		0x51A1A0	public: void MMDMusicManager::SetSpeedEventRange(float,float,unsigned char,int)
 		0x51A1D0	public: void MMDMusicManager::MatchMusicToPlayerSpeed(float)
 		0x51A2C0	public: void MMDMusicManager::Reset(void)
 		0x51A2D0	public: void MMDMusicManager::EchoOn(float,float)
 		0x51A3A0	public: void MMDMusicManager::EchoOff(void)
 		0x51A4E0	public: mmRaceSpeech::mmRaceSpeech(void)
 		0x51A580	public: mmRaceSpeech::~mmRaceSpeech(void)
 		0x51A590	public: void mmRaceSpeech::PlayPreRace(void)
 		0x51A660	public: void mmRaceSpeech::PlayUnlockRace(void)
 		0x51A6C0	public: void mmRaceSpeech::PlayUnlockVehicle(void)
 		0x51A720	public: void mmRaceSpeech::PlayUnlockTexture(void)
 		0x51A750	public: void mmRaceSpeech::PlayFinalCheckPoint(void)
 		0x51A780	public: void mmRaceSpeech::PlayFinalLap(void)
 		0x51A7A0	public: void mmRaceSpeech::PlayDamagePenalty(void)
 		0x51A7D0	public: void mmRaceSpeech::PlayRaceProgress(void)
 		0x51A800	public: void mmRaceSpeech::PlayResults(int,int)
 		0x51A840	public: void mmRaceSpeech::PlayResultsPoor(void)
 		0x51A890	public: void mmRaceSpeech::PlayResultsWin(void)
 		0x51A8E0	public: void mmRaceSpeech::PlayResultsMid(void)
 		0x51A930	public: bool mmRaceSpeech::LoadCityInfo(char *)
 		0x51AB80	public: bool mmRaceSpeech::LoadVehicleUnlock(char *)
 		0x51ABC0	public: bool mmRaceSpeech::LoadTextureUnlock(char *)
 		0x51AC00	public: bool mmRaceSpeech::LoadPreRace(char *)
 		0x51AC40	public: bool mmRaceSpeech::LoadResults(char *)
 		0x51AC80	public: bool mmRaceSpeech::LoadGroup(char *,int)
 		0x51AF10	private: void mmRaceSpeech::CheckRaceLoadSanity(float,int)
 		0x51AF20	private: bool mmRaceSpeech::SetReadState(char *,float,int *)
 		0x51B300	private: int mmRaceSpeech::locstrnicmp(char *,char *)
 		0x51B450	public: mmSpeechContainer::mmSpeechContainer(int,int,char *)
 		0x51B4C0	public: mmSpeechContainer::~mmSpeechContainer(void)
 		0x51B510	private: void mmSpeechContainer::InitCNR(char *)
 		0x51B5C0	private: void mmSpeechContainer::InitRace(int,int,char *)
 		0x51B6A0	private: void mmSpeechContainer::InitCC(int,char *)
 		0x51B7A0	public: void mmSpeechContainer::Stop(void)
 		0x51B7B0	public: void mmSpeechContainer::Update(void)
 		0x51B7E0	public: class mmRaceSpeech * mmSpeechContainer::GetRaceSpeechPtr(void)
 		0x51B7F0	public: class mmCCSpeech * mmSpeechContainer::GetCCSpeechPtr(void)
 		0x51B800	public: class mmCNRSpeech * mmSpeechContainer::GetCNRSpeechPtr(void)
 		0x51B810	public: mmCCSpeech::mmCCSpeech(void)
 		0x51B860	public: virtual mmCCSpeech::~mmCCSpeech(void)
 		0x51B900	public: void mmCCSpeech::PlayPreRace(void)
 		0x51B950	public: void mmCCSpeech::PlayUnlock(void)
 		0x51B970	public: void mmCCSpeech::PlayCheckPoint(int,float)
 		0x51B9B0	public: void mmCCSpeech::PlayResults(int)
 		0x51B9D0	public: void mmCCSpeech::PlayResultsPoor(void)
 		0x51B9F0	public: void mmCCSpeech::PlayResultsWin(void)
 		0x51BA10	public: bool mmCCSpeech::SetSubPath(char *)
 		0x51BAC0	public: bool mmCCSpeech::LoadUnlock(char *)
 		0x51BB00	public: bool mmCCSpeech::LoadPreRace(char *)
 		0x51BB40	public: bool mmCCSpeech::LoadResults(char *)
 		0x51BB80	public: bool mmCCSpeech::LoadGroup(char *,int)
 		0x51BDB0	public: bool mmCCSpeech::LoadCheckPointIndexInfo(char *)
 		0x51BF40	private: void mmCCSpeech::CheckRaceLoadSanity(float,int)
 		0x51BF50	private: bool mmCCSpeech::SetReadState(char *,float,int *)
 		0x51C0D0	private: int mmCCSpeech::locstrnicmp(char *,char *)
 		0x51C100	public: void VolumeDW::Set(float,float)
 		0x51C1C0	public: unsigned long VolumeDW::Value(void)
 		0x51C1F0	public: unsigned long MixerCTL::Init(void)
 		0x51C230	public: virtual MixerCTL::~MixerCTL(void)
 		0x51C240	public: void MixerCTL::AssignWaveBalance(float)
 		0x51C290	public: void MixerCTL::AssignCDBalance(float)
 		0x51C2E0	public: void MixerCTL::RefreshAll(unsigned long)
 		0x51C2F0	public: float MixerCTL::GetWaveBalance(void)
 		0x51C300	public: float MixerCTL::GetWaveVolume(void)
 		0x51C310	public: void MixerCTL::AssignWaveVolume(float)
 		0x51C330	public: void MixerCTL::AssignCDVolume(float)
 		0x51C350	public: float MixerCTL::GetCDBalance(void)
 		0x51C360	public: float MixerCTL::GetCDVolume(void)
 		0x51C370	public: unsigned long MixerCTL::AssignMixerVolume(float,unsigned long)
 		0x51C5C0	public: unsigned long MixerCTL::AssignMixerBalance(float,unsigned long)
 		0x51C870	public: float MixerCTL::GetMixerBalance(unsigned long)
 		0x51CAE0	public: void MixerCTL::SetDeviceNum(unsigned int)
 		0x51CB00	private: char * MixerCTL::GetErrorMessage(unsigned long)
 		0x51CBA0	private: long MixerCTL::WindowProc(struct HWND__ *,unsigned int,unsigned int,long)
 		0x51CBB0	public: virtual void * MixerCTL::`scalar deleting destructor'(unsigned int)
 		0x51CBE0	public: mmDirSnd::mmDirSnd(void)
 		0x51CC00	public: mmDirSnd::~mmDirSnd(void)
 		0x51CC10	public: void mmDirSnd::DeInit(short,short)
 		0x51CC50	public: static class mmDirSnd * mmDirSnd::Init(unsigned long,unsigned char,int,int,char *,short,short)
 		0x51CD90	public: virtual int mmDirSnd::InitPrimarySoundBuffer(unsigned long,unsigned char,char *)
 		0x51CE60	public: unsigned int mmDirSnd::EAXEnabled(void)
 		0x51CE70	public: unsigned int mmDirSnd::DSound3DEnabled(void)
 		0x51CE80	public: CDMan::CDMan(void)
 		0x51CEC0	public: virtual CDMan::~CDMan(void)
 		0x51CF00	public: unsigned long CDMan::Init(short)
 		0x51CFC0	public: unsigned long CDMan::PlayTrack(unsigned char,unsigned char)
 		0x51D0B0	public: unsigned long CDMan::ResumePlay(void)
 		0x51D0D0	public: unsigned long CDMan::PlayTrack(unsigned char,unsigned char,unsigned char,unsigned char,unsigned char)
 		0x51D1E0	public: unsigned long CDMan::Stop(void)
 		0x51D220	public: unsigned long CDMan::SeekTrack(unsigned char)
 		0x51D290	public: unsigned long CDMan::GetPosition(unsigned char *,unsigned char *,unsigned char *,unsigned char *)
 		0x51D310	private: virtual long CDMan::WindowProc(struct HWND__ *,unsigned int,unsigned int,long)
 		0x51D380	public: short CDMan::GetNumTracks(void)
 		0x51D3E0	public: virtual void * CDMan::`scalar deleting destructor'(unsigned int)
 		0x51D410	public: camPovCS::camPovCS(void)
 		0x51D520	public: virtual camPovCS::~camPovCS(void)
 		0x51D530	public: virtual void camPovCS::MakeActive(void)
 		0x51D540	public: virtual void camPovCS::Reset(void)
 		0x51D570	public: virtual void camPovCS::Update(void)
 		0x51D590	public: virtual void camPovCS::UpdateInput(void)
 		0x51D5A0	private: void camPovCS::UpdatePOV(void)
 		0x51D690	public: virtual void camPovCS::FileIO(class datParser &)
 		0x51D710	public: virtual void camPovCS::AfterLoad(void)
 		0x51D720	public: virtual void * camPovCS::`scalar deleting destructor'(unsigned int)
 		0x51D750	public: virtual void camBaseCS::SetST(float *)
 		0x51D760	public: virtual char * camPovCS::GetClassName(void)
 		0x51D770	public: camTrackCS::camTrackCS(void)
 		0x51DA80	public: virtual camTrackCS::~camTrackCS(void)
 		0x51DAE0	public: virtual void camTrackCS::MakeActive(void)
 		0x51DAF0	public: virtual void camTrackCS::AfterLoad(void)
 		0x51DB00	public: virtual void camTrackCS::Reset(void)
 		0x51DB50	public: virtual void camTrackCS::Update(void)
 		0x51DC60	public: virtual void camTrackCS::UpdateInput(void)
 		0x51DC70	private: void camTrackCS::UpdateCar(void)
 		0x51DEE0	private: void camTrackCS::UpdateHill(void)
 		0x51E400	private: void camTrackCS::UpdateTrack(void)
 		0x51EB30	private: void camTrackCS::UpdateSwing(void)
 		0x51EB40	private: void camTrackCS::PreApproach(void)
 		0x51ECC0	private: void camTrackCS::MinMax(class Matrix34)
 		0x51EED0	private: void camTrackCS::Collide(class Vector3)
 		0x51F920	public: void camTrackCS::SwingToRear(void)
 		0x51F980	private: void camTrackCS::Front(float)
 		0x51FA00	private: void camTrackCS::Rear(float)
 		0x51FA80	public: virtual void camTrackCS::FileIO(class datParser &)
 		0x51FD20	public: virtual void * camTrackCS::`scalar deleting destructor'(unsigned int)
 		0x51FD50	public: virtual Spline::~Spline(void)
 		0x51FD60	public: virtual char * camTrackCS::GetClassName(void)
 		0x51FD70	public: camViewCS::camViewCS(void)
 		0x51FE20	public: virtual camViewCS::~camViewCS(void)
 		0x51FE30	public: static class camViewCS * camViewCS::Instance(class vehCar &)
 		0x51FE90	public: void camViewCS::SetCam(class camCarCS *)
 		0x51FF30	public: int camViewCS::NewCam(class camCarCS *,int,float,class datCallback)
 		0x51FFC0	public: virtual void camViewCS::Update(void)
 		0x51FFF0	public: void camViewCS::Init(class vehCar *)
 		0x520010	public: virtual void camViewCS::Reset(void)
 		0x520080	public: void camViewCS::ForceMatrixDelta(class Matrix34 const &)
 		0x5200A0	public: void camViewCS::ForceMatrixDelta(class Vector3 const &)
 		0x5200C0	public: void camViewCS::OneShot(void)
 		0x5200D0	public: virtual void camViewCS::FileIO(class datParser &)
 		0x5200E0	public: virtual void * camViewCS::`scalar deleting destructor'(unsigned int)
 		0x520110	public: camPostCS::camPostCS(void)
 		0x520160	public: void camPostCS::Init(class vehCar *)
 		0x5201A0	public: virtual void camPostCS::Reset(void)
 		0x5201B0	public: virtual void camPostCS::MakeActive(void)
 		0x520210	public: virtual void camPostCS::Update(void)
 		0x520340	public: virtual void camPostCS::FileIO(class datParser &)
 		0x5203E0	public: virtual void * camPostCS::`scalar deleting destructor'(unsigned int)
 		0x520410	public: virtual void camBaseCS::UpdateInput(void)
 		0x520420	public: virtual char * camPostCS::GetClassName(void)
 		0x520430	public: camPreCS::camPreCS(void)
 		0x520480	public: void camPreCS::Init(class vehCar *)
 		0x5204C0	public: virtual void camPreCS::Reset(void)
 		0x5204D0	public: virtual void camPreCS::MakeActive(void)
 		0x5204F0	public: virtual void camPreCS::Update(void)
 		0x520550	public: virtual void camPreCS::FileIO(class datParser &)
 		0x5205D0	public: virtual void * camPreCS::`scalar deleting destructor'(unsigned int)
 		0x520600	public: virtual char * camPreCS::GetClassName(void)
 		0x520610	public: camPointCS::camPointCS(void)
 		0x520690	public: virtual void camPointCS::Reset(void)
 		0x5206A0	public: virtual void camPointCS::MakeActive(void)
 		0x5206B0	public: void camPointCS::SetPos(class Vector3 &)
 		0x5206F0	public: void camPointCS::SetMaxDist(float)
 		0x520710	public: void camPointCS::SetMinDist(float)
 		0x520730	public: void camPointCS::SetAppRate(float)
 		0x520740	public: void camPointCS::SetVel(class Vector3 &)
 		0x520760	public: class Vector3 camPointCS::GetPos(void)
 		0x520790	public: virtual void camPointCS::Update(void)
 		0x5209F0	public: virtual void * camPointCS::`scalar deleting destructor'(unsigned int)
 		0x520A20	public: virtual char * camPointCS::GetClassName(void)
 		0x520A30	public: camAICS::camAICS(void)
 		0x520A70	public: void camAICS::Init(class vehCar *)
 		0x520AB0	public: virtual void camAICS::Reset(void)
 		0x520AC0	public: void camAICS::SetPosition(class Vector3 &)
 		0x520AE0	public: void camAICS::SetMatrix(class Matrix34 *)
 		0x520BA0	public: virtual void camAICS::MakeActive(void)
 		0x520C50	public: virtual void camAICS::Update(void)
 		0x520F80	public: virtual void * camAICS::`scalar deleting destructor'(unsigned int)
 		0x520FB0	public: camPolarCS::camPolarCS(void)
 		0x521010	public: virtual void camPolarCS::Reset(void)
 		0x521020	public: virtual void camPolarCS::MakeActive(void)
 		0x521030	public: virtual void camPolarCS::Update(void)
 		0x521380	public: virtual void camPolarCS::FileIO(class datParser &)
 		0x521430	public: virtual void * camPolarCS::`scalar deleting destructor'(unsigned int)
 		0x521460	public: virtual char * camPolarCS::GetClassName(void)
 		0x521470	public: camCarCS::camCarCS(void)
 		0x521490	public: virtual camCarCS::~camCarCS(void)
 		0x5214A0	public: void camCarCS::Init(class vehCar *,char *)
 		0x5214E0	public: virtual void camCarCS::FileIO(class datParser &)
 		0x5214F0	public: virtual void * camCarCS::`scalar deleting destructor'(unsigned int)
 		0x521520	public: virtual void camBaseCS::MakeActive(void)
 		0x521530	public: camTransitionCS::camTransitionCS(void)
 		0x5215C0	public: virtual camTransitionCS::~camTransitionCS(void)
 		0x5215D0	public: void camTransitionCS::Init(class vehCar *)
 		0x521600	public: virtual void camTransitionCS::Reset(void)
 		0x521610	public: virtual void camTransitionCS::Update(void)
 		0x521B90	public: virtual void camTransitionCS::ForceMatrixDelta(class Vector3 const &)
 		0x521BC0	public: void camTransitionCS::NewTransition(class camCarCS *,class camCarCS *)
 		0x521BF0	public: void camTransitionCS::NextTransition(class camCarCS *)
 		0x521C30	public: void camTransitionCS::StartTransition(void)
 		0x521CA0	public: void camTransitionCS::StartNextTransition(void)
 		0x521CE0	public: void camTransitionCS::ReverseTransition(void)
 		0x521D30	public: virtual void * camTransitionCS::`scalar deleting destructor'(unsigned int)
 		0x521D60	public: camBaseCS::camBaseCS(void)
 		0x521DF0	public: virtual camBaseCS::~camBaseCS(void)
 		0x521E00	public: virtual char const * camBaseCS::GetDirName(void)
 		0x521E10	public: int camBaseCS::IsViewCSInTransition(void)
 		0x521E30	public: void camBaseCS::UpdateView(void)
 		0x521E60	public: virtual void camBaseCS::ForceMatrixDelta(class Vector3 const &)
 		0x521EA0	public: virtual void camBaseCS::FileIO(class datParser &)
 		0x521F30	public: virtual void camBaseCS::AfterLoad(void)
 		0x521F40	public: virtual void * camBaseCS::`scalar deleting destructor'(unsigned int)
 		0x521F70	public: camAppCS::camAppCS(void)
 		0x522050	public: virtual camAppCS::~camAppCS(void)
 		0x522060	protected: void camAppCS::ApproachIt(void)
 		0x522090	private: void camAppCS::UpdateApproach(void)
 		0x522650	private: void camAppCS::UpdateMaxDist(void)
 		0x522880	private: int camAppCS::DApproach(float &,float,float,float,float &,float)
 		0x5229D0	public: virtual void camAppCS::FileIO(class datParser &)
 		0x522B50	public: virtual void * camAppCS::`scalar deleting destructor'(unsigned int)
 		0x522B80	public: bool Vector3::IsEqual(class Vector3 const &)const 
 		0x522BC0	public: Spline::Spline(void)
 		0x522BF0	public: void Spline::Init(float *,int)
 		0x522D00	public: int Spline::InRange(void)
 		0x522D50	public: void Spline::CalcCoeff(void)
 		0x522E60	public: void Spline::SetValue(float *)
 		0x522ED0	public: void Spline::SetGoal(float *,float)
 		0x522FB0	public: void Spline::Solve(float)
 		0x5230E0	public: void Spline::Print(int)
 		0x5231E0	public: void Spline::FixTimeStop(void)
 		0x523210	public: virtual void Spline::Update(void)
 		0x523260	public: virtual void * Spline::`scalar deleting destructor'(unsigned int)
 		0x523310	public: void mmStatePack::SetDefaults(char *,char *)
 		0x523590	public: bool mmStatePack::ParseStateArgs(void)
 		0x5235A0	public: NetStartArray::NetStartArray(void)
 		0x5235B0	public: NetStartArray::~NetStartArray(void)
 		0x5235C0	public: void NetStartArray::Clear(void)
 		0x5235D0	public: int NetStartArray::GetIndex(unsigned long)
 		0x5235F0	public: void NetStartArray::ClearIndex(unsigned long)
 		0x523610	public: int NetStartArray::AssignOpenIndex(unsigned long)
 		0x523650	public: void NetStartArray::Init(unsigned long *)
 		0x5237B0	public: mmStatePack::~mmStatePack(void)
 		0x523800	public: mmStatePack::mmStatePack(void)
 		0x523850	public: virtual mmPlayerData::~mmPlayerData(void)
 		0x5238B0	public: virtual void * mmPlayerData::`scalar deleting destructor'(unsigned int)
 		0x5238E0	public: mmRewardList::mmRewardList(void)
 		0x5238F0	public: mmRewardList::~mmRewardList(void)
 		0x523930	public: void mmRewardList::Init(int)
 		0x5239B0	public: bool mmRewardList::Load(char *,char *,char *)
 		0x523C90	public: class mmRewardRecord * mmRewardList::GetRecord(int)
 		0x523CA0	public: static void mmRewardList::UnlockPlayerRewards(char *)
 		0x523E70	public: static bool mmRewardList::CheckReward(char *,int,class mmRewardRecord *)
 		0x5240D0	public: void * mmRewardRecord::`vector deleting destructor'(unsigned int)
 		0x524140	public: mmRewardRecord::mmRewardRecord(void)
 		0x524160	public: mmCityList::mmCityList(void)
 		0x524180	public: virtual mmCityList::~mmCityList(void)
 		0x5241E0	public: void mmCityList::Init(int)
 		0x5241F0	public: class mmCityInfo * mmCityList::GetCityInfo(int)
 		0x524220	public: class mmCityInfo * mmCityList::GetCityInfo(char *)
 		0x524270	public: int mmCityList::GetCityID(char *)
 		0x5242C0	public: void mmCityList::SetCurrentCity(char *)
 		0x5242F0	public: void mmCityList::SetCurrentCity(int)
 		0x524320	public: class mmCityInfo * mmCityList::GetCurrentCity(void)
 		0x524330	public: void mmCityList::Load(char *)
 		0x524420	public: void mmCityList::Print(void)
 		0x524460	bool isCityInfoFile(char const *)
 		0x5244C0	void LoadCityCB(char const *,bool)
 		0x5244F0	public: void mmCityList::LoadAll(void)
 		0x524520	public: virtual void * mmCityList::`vector deleting destructor'(unsigned int)
 		0x524550	public: mmVehList::mmVehList(void)
 		0x524570	public: virtual mmVehList::~mmVehList(void)
 		0x5245D0	public: void mmVehList::Init(int)
 		0x5245E0	public: class mmVehInfo * mmVehList::GetVehicleInfo(int)
 		0x524610	public: class mmVehInfo * mmVehList::GetVehicleInfo(char *)
 		0x524690	public: void mmVehList::SetDefaultVehicle(char *)
 		0x5246B0	public: int mmVehList::GetVehicleID(char *)
 		0x524720	public: void mmVehList::Load(char *)
 		0x524810	public: void mmVehList::Print(void)
 		0x524860	bool isVehInfoFile(char const *)
 		0x5248D0	void LoadVehListCB(char const *,bool)
 		0x524950	public: void mmVehList::LoadAll(void)
 		0x524A00	public: virtual void * mmVehList::`vector deleting destructor'(unsigned int)
 		0x524A30	public: mmMiscData::mmMiscData(void)
 		0x524AA0	public: virtual mmMiscData::~mmMiscData(void)
 		0x524B00	public: void mmMiscData::Reset(void)
 		0x524B20	public: int mmMiscData::Open(char *)
 		0x524C90	public: int mmMiscData::Close(void)
 		0x524CC0	public: int mmMiscData::Init(char *,int,int,int)
 		0x524EF0	private: long mmMiscData::GetFileOffset(int,int,int,int)
 		0x524F90	public: class mmRecord mmMiscData::GetRecord(int,int,int,int)
 		0x525120	public: int mmMiscData::NewRecord(int,char *,float,int,char *,int,int)
 		0x525450	public: virtual void * mmMiscData::`scalar deleting destructor'(unsigned int)
 		0x525480	public: virtual void * mmRecord::`scalar deleting destructor'(unsigned int)
 		0x5254B0	public: mmPlayerConfig::mmPlayerConfig(void)
 		0x525560	public: virtual mmPlayerConfig::~mmPlayerConfig(void)
 		0x5255D0	public: void mmPlayerConfig::operator=(class mmPlayerConfig &)
 		0x525750	public: int mmPlayerConfig::Load(char *)
 		0x5257B0	public: int mmPlayerConfig::LoadBinary(char *)
 		0x525A30	public: int mmPlayerConfig::SaveBinary(char *)
 		0x525C70	public: void mmPlayerConfig::SetDefaults(void)
 		0x525C80	public: int mmPlayerConfig::Save(char *,int)
 		0x525D20	public: void mmPlayerConfig::SetAudio(void)
 		0x525E20	public: void mmPlayerConfig::SetControls(void)
 		0x525F10	public: void mmPlayerConfig::GetCustom(void)
 		0x525F40	public: void mmPlayerConfig::SetCustom(void)
 		0x525F70	public: mmGfxCFG::mmGfxCFG(void)
 		0x525FB0	public: void mmGfxCFG::Get(void)
 		0x526020	public: void mmGfxCFG::Set(void)
 		0x526090	public: void mmPlayerConfig::GetGraphics(void)
 		0x5260A0	public: void mmPlayerConfig::SetGraphics(void)
 		0x5260B0	public: void mmPlayerConfig::GetAudio(void)
 		0x526120	public: void mmPlayerConfig::GetControls(void)
 		0x526200	public: void mmPlayerConfig::GetViewSettings(void)
 		0x526220	public: void mmPlayerConfig::SetViewSettings(void)
 		0x526240	public: void mmPlayerConfig::DefaultAudio(void)
 		0x5262F0	public: void mmPlayerConfig::DefaultControls(void)
 		0x526350	public: void mmPlayerConfig::DefaultViewSettings(void)
 		0x526390	public: void mmPlayerConfig::Reset(void)
 		0x5263A0	public: void mmPlayerConfig::DefaultGraphics(void)
 		0x5264D0	public: virtual void * mmPlayerConfig::`scalar deleting destructor'(unsigned int)
 		0x526520	public: mmPlayerDirectory::mmPlayerDirectory(void)
 		0x526560	public: virtual mmPlayerDirectory::~mmPlayerDirectory(void)
 		0x5265D0	public: void mmPlayerDirectory::NewDirectory(int)
 		0x526610	public: void mmPlayerDirectory::SetPlayer(int,char *,char *)
 		0x526640	public: void mmPlayerDirectory::SetLastPlayer(char *)
 		0x526690	public: char * mmPlayerDirectory::GetPlayer(int)
 		0x5266C0	public: int mmPlayerDirectory::GetNumPlayers(void)
 		0x5266D0	public: char * mmPlayerDirectory::GetLastPlayer(void)
 		0x526700	public: int mmPlayerDirectory::AddPlayer(char *)
 		0x526830	private: void mmPlayerDirectory::CreatePlayer(char *,char *)
 		0x526930	public: int mmPlayerDirectory::FindPlayer(char *)
 		0x5269A0	public: char * mmPlayerDirectory::GetFileName(char *)
 		0x526A30	public: char * mmPlayerDirectory::GetPlayerName(char *)
 		0x526AC0	public: char * mmPlayerDirectory::GetFileName(int)
 		0x526AF0	private: char * mmPlayerDirectory::MakeFileName(void)
 		0x526BB0	public: int mmPlayerDirectory::RemovePlayer(char *)
 		0x526CA0	public: int mmPlayerDirectory::Load(char *)
 		0x526CD0	public: int mmPlayerDirectory::Save(char *,int)
 		0x526D70	public: int mmPlayerDirectory::SaveBinary(char *)
 		0x526E70	public: int mmPlayerDirectory::LoadBinary(char *)
 		0x526FB0	public: virtual void * mmPlayerDirectory::`scalar deleting destructor'(unsigned int)
 		0x526FE0	public: mmPlayerData::mmPlayerData(void)
 		0x5270C0	public: void mmPlayerData::operator=(class mmPlayerData &)
 		0x5271B0	public: int mmPlayerData::OpenCityRecord(char *)
 		0x527220	public: int mmPlayerData::CloseCityRecord(void)
 		0x527230	public: int mmPlayerData::GetCheckpointProgress(char *,int)
 		0x527250	public: float mmPlayerData::GetTagID(void)
 		0x527260	public: void mmPlayerData::SetTagID(float)
 		0x527270	public: int mmPlayerData::GetProgress(char *,int)
 		0x5272A0	public: int mmPlayerData::GetPassedMask(char *,int)
 		0x527370	public: int mmPlayerData::GetNumPassed(char *,int)
 		0x527440	public: int mmPlayerData::GetTotalPassed(char *)
 		0x527530	public: int mmPlayerData::GetScore(char *,int)
 		0x527710	public: int mmPlayerData::GetTotalScore(char *)
 		0x527890	public: int mmPlayerData::ResolveCheckpointProgress(char *)
 		0x5279D0	public: int mmPlayerData::ResolveCrashProgress(char *)
 		0x527B30	public: int mmPlayerData::RegisterFinish(class mmPlayerRecord,int,int)
 		0x527BB0	public: void mmPlayerData::Reset(void)
 		0x527C30	public: void mmPlayerData::SetCity(char *)
 		0x527C70	public: char * mmPlayerData::GetCity(void)
 		0x527C80	public: void mmPlayerData::SetName(char *)
 		0x527CC0	public: char * mmPlayerData::GetName(void)
 		0x527CD0	public: void mmPlayerData::SetNetName(char *)
 		0x527D10	public: char * mmPlayerData::GetNetName(void)
 		0x527D20	public: void mmPlayerData::SetFileName(char *)
 		0x527D60	public: char * mmPlayerData::GetFileName(void)
 		0x527D70	public: int mmPlayerData::Load(char *)
 		0x527DA0	public: int mmPlayerData::Save(char *,int)
 		0x527E40	public: unsigned int mmPlayerData::ComputeCRC(void)
 		0x527EF0	public: int mmPlayerData::LoadBinary(char *)
 		0x5280B0	public: int mmPlayerData::SaveBinary(char *)
 		0x528220	public: virtual mmPlayerCityRecord::~mmPlayerCityRecord(void)
 		0x528230	public: mmInfoBase::mmInfoBase(void)
 		0x528260	public: int mmInfoBase::Load(char *)
 		0x528310	public: int mmInfoBase::Save(char *)
 		0x5283C0	public: void mmInfoBase::SetIOPath(char *)
 		0x5283E0	public: mmRecord::mmRecord(void)
 		0x528430	public: virtual mmRecord::~mmRecord(void)
 		0x528440	public: void mmRecord::Reset(void)
 		0x528480	public: float mmRecord::GetTime(void)
 		0x528490	public: char * mmRecord::GetCarName(void)
 		0x5284A0	public: char * mmRecord::GetName(void)
 		0x5284B0	public: int mmRecord::GetPassed(void)
 		0x5284C0	public: int mmRecord::GetScore(void)
 		0x5284D0	public: void mmRecord::SetTime(float)
 		0x5284E0	public: void mmRecord::SetCarName(char *)
 		0x528500	public: void mmRecord::SetName(char *)
 		0x528540	public: void mmRecord::SetPassed(int)
 		0x528560	public: void mmRecord::SetScore(int)
 		0x528570	public: void mmRecord::operator=(class mmRecord &)
 		0x528600	public: int mmRecord::SaveBinary(class Stream *)
 		0x528680	public: int mmRecord::LoadBinary(class Stream *)
 		0x528700	public: unsigned int mmRecord::ComputeCRC(void)
 		0x528750	public: mmPlayerRecord::mmPlayerRecord(void)
 		0x5287A0	public: virtual mmPlayerRecord::~mmPlayerRecord(void)
 		0x5287B0	public: void mmPlayerRecord::Reset(void)
 		0x5287E0	public: void mmPlayerRecord::operator=(class mmPlayerRecord &)
 		0x528830	public: int mmPlayerRecord::operator==(class mmPlayerRecord const &)
 		0x5288C0	public: unsigned int mmPlayerRecord::ComputeCRC(void)
 		0x528910	public: int mmPlayerRecord::SaveBinary(class Stream *)
 		0x528990	public: int mmPlayerRecord::LoadBinary(class Stream *)
 		0x528A10	public: mmPlayerCityRecord::mmPlayerCityRecord(void)
 		0x528A60	public: void mmPlayerCityRecord::Reset(void)
 		0x528A70	public: unsigned int mmPlayerCityRecord::ComputeCRC(void)
 		0x528B10	public: void mmPlayerCityRecord::InitCityRecord(char *,float,int,int,int,int)
 		0x528DB0	public: int mmPlayerCityRecord::Open(char *,float)
 		0x528FA0	public: int mmPlayerCityRecord::GetRecord(class mmPlayerRecord &,int,int)
 		0x5290C0	public: int mmPlayerCityRecord::NewRecord(class mmPlayerRecord,int,int)
 		0x529360	public: int mmPlayerCityRecord::Close(void)
 		0x529490	public: int mmPlayerCityRecord::GetNumPassed(int)
 		0x529580	public: int mmPlayerCityRecord::GetNumRaces(int)
 		0x5295E0	public: unsigned long mmPlayerCityRecord::GetPassedMask(int)
 		0x529640	private: long mmPlayerCityRecord::GetFileOffset(int,int)
 		0x5296F0	public: virtual void * mmPlayerCityRecord::`scalar deleting destructor'(unsigned int)
 		0x529720	public: mmVehInfo::mmVehInfo(void)
 		0x529770	public: virtual mmVehInfo::~mmVehInfo(void)
 		0x529780	void mygetstring(struct _iobuf *,char *)
 		0x5297B0	public: int mmVehInfo::Load(char *)
 		0x529A00	public: int mmVehInfo::HasColorVariations(void)
 		0x529A20	public: void mmVehInfo::Print(void)
 		0x529AA0	public: unsigned long mmVehInfo::GetTuningCRC(void)
 		0x529AB0	public: void mmVehInfo::ComputeTuningCRC(void)
 		0x529B50	public: virtual void * mmVehInfo::`scalar deleting destructor'(unsigned int)
 		0x529B80	public: mmRaceData::mmRaceData(void)
 		0x529B90	public: mmRaceData::~mmRaceData(void)
 		0x529BA0	public: int mmRaceData::Load(char *,char *)
 		0x529EB0	public: int mmRaceData::GetNumRaces(void)
 		0x529EC0	public: char * mmRaceData::GetRaceName(int)
 		0x529ED0	public: int mmRaceData::GetCarType(int,enum dgSkillLevel)
 		0x529F00	public: int mmRaceData::GetNumLaps(int,enum dgSkillLevel)
 		0x529F30	public: float mmRaceData::GetTimeLimit(int,enum dgSkillLevel)
 		0x529F60	public: int mmRaceData::GetNumOpponents(int,enum dgSkillLevel)
 		0x529F90	public: int mmRaceData::GetNumCops(int,enum dgSkillLevel)
 		0x529FC0	public: int mmRaceData::GetTimeOfDay(int,enum dgSkillLevel)
 		0x529FF0	public: int mmRaceData::GetWeather(int,enum dgSkillLevel)
 		0x52A020	public: float mmRaceData::GetPedDensity(int,enum dgSkillLevel)
 		0x52A050	public: float mmRaceData::GetAmbientDensity(int,enum dgSkillLevel)
 		0x52A080	public: float mmRaceData::GetDifficulty(int,enum dgSkillLevel)
 		0x52A0B0	public: mmPositions::mmPositions(void)
 		0x52A0C0	public: mmPositions::~mmPositions(void)
 		0x52A0E0	public: void mmPositions::Init(int)
 		0x52A110	public: int mmPositions::Load(char *)
 		0x52A300	public: int mmPositions::GetCount(void)
 		0x52A310	public: class Vector4 & mmPositions::GetVector4(int)
 		0x52A340	public: int mmPositions::GetFrameRate(int)
 		0x52A370	public: int mmPositions::Dump(char *)
 		0x52A380	public: int mmPositions::Recall(int,class Matrix34 *,int *,char *)
 		0x52A410	public: int mmPositions::Register(class Vector4 &,int,int,int,int,char *)
 		0x52A540	public: mmCityInfo::mmCityInfo(void)
 		0x52A560	public: virtual mmCityInfo::~mmCityInfo(void)
 		0x52A570	public: int mmCityInfo::Load(char *)
 		0x52A8C0	public: virtual void * mmCityInfo::`scalar deleting destructor'(unsigned int)
 		0x52A8F0	unsigned long UpdateCrc(unsigned char *,unsigned int)
 		0x52A950	void testsuperq(void)
 		0x52A990	public: mmInput::mmInput(void)
 		0x52AB90	public: virtual mmInput::~mmInput(void)
 		0x52ACB0	public: int mmInput::AttachToPipe(void)
 		0x52B170	public: virtual void mmInput::Reset(void)
 		0x52B1B0	public: void mmInput::IOInit(int,struct LocString *,long)
 		0x52B1E0	public: void mmInput::AutoSetup(void)
 		0x52B200	public: void mmInput::SaveCB(void)
 		0x52B240	public: void mmInput::RestoreDefaultConfig(int)
 		0x52B290	public: void mmInput::SetDefaultConfig(int)
 		0x52C380	public: void mmInput::Init(int)
 		0x52C570	public: void mmInput::FlagIODevChanged(void)
 		0x52C590	public: int mmInput::ReturnStateCaptured(void)
 		0x52C5B0	public: void mmInput::CaptureState(int)
 		0x52C5E0	public: int mmInput::BuildCaptureIO(int,class mmIO *,union eqEvent)
 		0x52C7A0	public: void mmInput::ForceAssignment(class mmIO *)
 		0x52C7C0	public: int mmInput::SanityCheck(class mmIO *,int,int)
 		0x52C830	public: int mmInput::IsAlreadyAssigned(class mmIO *,int,int,int)
 		0x52C920	public: void mmInput::AssignIO(class mmIO *,int,int)
 		0x52C9B0	public: virtual void mmInput::Update(void)
 		0x52CA80	public: int mmInput::PollStates(void)
 		0x52CB40	public: int mmInput::PollSuperQ(void)
 		0x52CB90	public: void mmInput::Flush(void)
 		0x52CBF0	public: void mmInput::ClearEventHitFlags(void)
 		0x52CC10	private: void mmInput::ProcessMouseEvents(void)
 		0x52CC70	private: void mmInput::ProcessKeyboardEvents(void)
 		0x52CCC0	private: void mmInput::GetBufferedKeyboardData(void)
 		0x52CCE0	private: int mmInput::GetNextKeyboardEvent(union eqEvent *)
 		0x52CD30	private: void mmInput::ProcessEvents(void)
 		0x52CD50	private: __int64 mmInput::ProcessStates(void)
 		0x52CE30	private: __int64 mmInput::ScanState(class mmIO *)
 		0x52CFE0	private: int mmInput::EventToButton(int)
 		0x52D010	private: void mmInput::ProcessJoyEvents(void)
 		0x52D520	private: __int64 mmInput::ScanForEvent(union eqEvent *)
 		0x52D5E0	private: void mmInput::PutEventInQueue(__int64)
 		0x52D610	private: void mmInput::PollContinuous(class mmIO *)
 		0x52D950	public: float mmInput::GetThrottle(void)
 		0x52D970	public: float mmInput::GetThrottleVal(void)
 		0x52D9E0	public: float mmInput::GetBrakes(void)
 		0x52DA00	public: float mmInput::GetBrakesVal(void)
 		0x52DA70	public: float mmInput::GetHandBrake(void)
 		0x52DAF0	private: float mmInput::FilterDiscreteSteering(float)
 		0x52DC80	public: float mmInput::FilterGamepadSteering(void)
 		0x52DE90	public: float mmInput::GetSteering(float (__cdecl*)(float))
 		0x52DF60	public: float mmInput::GetCamPan(void)
 		0x52E0A0	public: int mmInput::DeviceConnected(void)
 		0x52E0C0	public: int mmInput::JoystickConnected(void)
 		0x52E0D0	public: int mmInput::GamepadConnected(void)
 		0x52E0E0	public: int mmInput::WheelConnected(void)
 		0x52E0F0	public: void mmInput::SetDeadZone(float)
 		0x52E120	public: int mmInput::JoystickHasCoolie(void)
 		0x52E140	public: int mmInput::JoystickHasThrottle(void)
 		0x52E160	public: int mmInput::WheelHas3Axis(void)
 		0x52E1A0	public: int mmInput::DoingFF(void)
 		0x52E1D0	public: void mmInput::StopAllFF(void)
 		0x52E1E0	public: void mmInput::SetForceFeedbackScale(float)
 		0x52E230	public: void mmInput::SetRoadForceScale(float)
 		0x52E280	public: int mmInput::ToggleFFEnabled(int)
 		0x52E2B0	public: int mmInput::FFPlay(int)
 		0x52E2E0	public: int mmInput::FFStop(int)
 		0x52E310	public: int mmInput::FFIsPlaying(int)
 		0x52E340	public: int mmInput::FFSetValues(int,float,float)
 		0x52E380	public: int mmInput::PopEvent(int *)
 		0x52E3B0	public: int mmInput::LoadConfig(class Stream *)
 		0x52E440	public: int mmInput::BinaryLoadConfig(class Stream *)
 		0x52E500	public: int mmInput::SaveConfig(class Stream *)
 		0x52E580	public: int mmInput::BinarySaveConfig(class Stream *)
 		0x52E610	public: void mmInput::PrintIODev(void)
 		0x52E6E0	public: int mmInput::SaveCodeConfig(class Stream *)
 		0x52EDC0	public: virtual void * mmInput::`scalar deleting destructor'(unsigned int)
 		0x52EDF0	public: void * mmIO::`vector deleting destructor'(unsigned int)
 		0x52EE50	public: virtual void * mmIODev::`vector deleting destructor'(unsigned int)
 		0x52EEB0	public: mmIO::mmIO(void)
 		0x52EED0	public: mmIO::~mmIO(void)
 		0x52EEE0	public: void mmIO::Clear(void)
 		0x52EF00	public: void mmIO::Init(char *,int,long)
 		0x52EF60	public: void mmIO::InitDev(int,__int64,int,int,int)
 		0x52F010	public: void mmIO::Assign(int,int)
 		0x52F070	public: int mmIO::operator==(union eqEvent *)
 		0x52F0C0	public: void mmIO::GetDescription(char *)
 		0x52F110	public: int mmIO::Write(class Stream *)
 		0x52F150	public: int mmIO::Read(class Stream *)
 		0x52F220	public: int mmIO::CompareComponent(int)
 		0x52F2F0	public: void mmIO::ForceSettingAcrossConfigs(int)
 		0x52F3C0	public: mmIODev::mmIODev(void)
 		0x52F400	public: virtual mmIODev::~mmIODev(void)
 		0x52F410	public: void mmIODev::Init(int,__int64)
 		0x52F440	public: void mmIODev::Assign(int,int,int)
 		0x52F570	public: int mmIODev::operator==(union eqEvent *)
 		0x52F5D0	int ConvertDItoString(int,char *,int)
 		0x52F630	public: void mmIODev::GetDescription(char *)
 		0x52F8F0	public: int mmIODev::GetComponentType(int,int)
 		0x52F950	public: int mmIODev::SanityCheckioType(int,int,int)
 		0x52F9D0	public: void mmIODev::Print(int)
 		0x52FAA0	public: int mmIODev::Write(class Stream *)
 		0x52FAF0	public: int mmIODev::WriteBinary(class Stream *)
 		0x52FB40	public: int mmIODev::Read(class Stream *)
 		0x52FB90	public: int mmIODev::ReadBinary(class Stream *)
 		0x52FBE0	public: virtual void * mmIODev::`scalar deleting destructor'(unsigned int)
 		0x52FC10	int __stdcall inputEnumDeviceProc(struct DIDEVICEINSTANCEA *,void *)
 		0x52FC40	public: mmJoyMan::mmJoyMan(void)
 		0x52FC50	public: mmJoyMan::~mmJoyMan(void)
 		0x52FC90	public: int mmJoyMan::Init(struct HINSTANCE__ *,struct HWND__ *)
 		0x52FDF0	public: int mmJoyMan::ButtonToBit(int)
 		0x52FE20	public: int mmJoyMan::QJoystick(void)
 		0x52FE30	public: void mmJoyMan::Update(void)
 		0x52FE60	public: float mmJoyMan::GetJoyAxis(int,int)
 		0x52FEA0	public: int mmJoyMan::GetJoyButton(int,int)
 		0x52FEF0	public: int mmJoyMan::PollJoyButtons(void)
 		0x52FF50	public: int mmJoyMan::PollJoyAxes(void)
 		0x52FF90	public: void mmJoyMan::SetCapture(int)
 		0x530000	public: int mmJoyMan::GetOneButton(long)
 		0x530030	public: class mmEffectFF * mmJoyMan::GetFFEffect(int)
 		0x530060	public: int mmJoyMan::ToggleEnabled(int)
 		0x5300A0	public: int mmJoyMan::FFPlay(int)
 		0x5300D0	public: int mmJoyMan::FFStop(int)
 		0x530100	public: int mmJoyMan::FFIsPlaying(int)
 		0x530130	public: int mmJoyMan::FFSetValues(int,float,float)
 		0x530170	public: void mmJoyMan::StopAllFF(void)
 		0x530190	public: int mmJoyMan::HasCoolie(void)
 		0x5301B0	public: int mmJoyMan::HasThrottle(void)
 		0x5301D0	public: void * mmJoystick::`vector deleting destructor'(unsigned int)
 		0x530230	public: mmJaxis::mmJaxis(void)
 		0x530250	public: mmJaxis::~mmJaxis(void)
 		0x530260	public: void mmJaxis::SetRange(float,float)
 		0x530280	public: void mmJaxis::Normalize(float)
 		0x5302A0	public: void mmJaxis::NormalizePOV(unsigned long)
 		0x5302E0	public: int mmJaxis::Capture(void)
 		0x530310	public: void mmJaxis::ResetCapture(void)
 		0x530330	public: mmJoystick::mmJoystick(void)
 		0x5303B0	public: mmJoystick::~mmJoystick(void)
 		0x5304B0	public: int mmJoystick::Init(struct IDirectInputDevice2A *,struct HWND__ *)
 		0x5305C0	public: int mmJoystick::inputPrepareDevice(void)
 		0x530770	public: int mmJoystick::SetDeadZone(float)
 		0x530810	public: int mmJoystick::DisableAutoCenter(void)
 		0x530860	public: unsigned long mmJoystick::Poll(void)
 		0x530970	public: float mmJoystick::GetAxis(int)
 		0x530A70	public: float mmJoystick::GetButton(int)
 		0x530AA0	public: void mmJoystick::Update(void)
 		0x530B30	public: void mmJoystick::ResetAxisCapture(void)
 		0x530BB0	public: void mmJoystick::InputCreateEffect(void)
 		0x530CE0	public: void mmJoystick::InputInitEffect(void)
 		0x530D20	public: void mmJoystick::InputStopEffect(void)
 		0x530D60	public: int mmJoystick::SetShake(unsigned long,unsigned long)
 		0x530D90	public: int mmJoystick::PlayShake(void)
 		0x530DB0	public: int mmJoystick::StopShake(void)
 		0x530DD0	public: int mmJoystick::PlayCollision(void)
 		0x530DF0	public: int mmJoystick::SetSteer(long)
 		0x530E10	public: int mmJoystick::PlaySteer(void)
 		0x530E30	public: int mmJoystick::StopSteer(void)
 		0x530E50	public: int mmJoystick::SetFriction(long)
 		0x530E70	public: int mmJoystick::PlayFriction(void)
 		0x530E90	public: int mmJoystick::StopFriction(void)
 		0x530EB0	public: class mmEffectFF * mmJoystick::GetFFEffect(int)
 		0x530F00	public: int mmJoystick::GetNumButtons(void)
 		0x530F10	public: void mmJoystick::PrintDeviceCaps(void)
 		0x5310E0	void DecodeDIErrorMFlag(long)
 		0x5314A0	struct LocString * AngelReadKeyString(unsigned int)
 		0x5314E0	int __stdcall inputEnumEffectTypeProc(struct DIEFFECTINFOA const *,void *)
 		0x531540	public: mmEffectFF::mmEffectFF(void)
 		0x5315B0	public: mmEffectFF::~mmEffectFF(void)
 		0x5315D0	public: virtual int mmEffectFF::Play(void)
 		0x5315E0	public: virtual int mmEffectFF::Stop(void)
 		0x5315F0	public: virtual int mmEffectFF::SetValues(float,float)
 		0x531600	public: virtual int mmCollideFF::Init(struct IDirectInputDevice2A *)
 		0x5317B0	public: virtual int mmCollideFF::SetValues(float,float)
 		0x5317E0	public: int mmCollideFF::Assign(long,long)
 		0x5318E0	public: virtual int mmCollideFF::Play(void)
 		0x531930	public: virtual int mmCollideFF::Stop(void)
 		0x531940	public: virtual int mmRoadFF::Init(struct IDirectInputDevice2A *)
 		0x531A40	public: virtual int mmRoadFF::SetValues(float,float)
 		0x531A70	public: int mmRoadFF::Assign(long,long)
 		0x531B60	public: virtual int mmRoadFF::Play(void)
 		0x531BD0	public: virtual int mmRoadFF::Stop(void)
 		0x531C20	public: virtual int mmFrictionFF::Init(struct IDirectInputDevice2A *)
 		0x531D30	public: virtual int mmFrictionFF::SetValues(float,float)
 		0x531D60	public: int mmFrictionFF::Assign(long)
 		0x531E20	public: virtual int mmFrictionFF::Play(void)
 		0x531E80	public: virtual int mmFrictionFF::Stop(void)
 		0x531EC0	public: virtual int mmSpringFF::Init(struct IDirectInputDevice2A *)
 		0x531FC0	public: virtual int mmSpringFF::SetValues(float,float)
 		0x531FF0	public: int mmSpringFF::Assign(long)
 		0x5320E0	public: virtual int mmSpringFF::Play(void)
 		0x532150	public: virtual int mmSpringFF::Stop(void)
 		0x532190	void ddGDIFlip(void)
 		0x5321A0	public: mmText::mmText(void)
 		0x5321B0	public: mmText::~mmText(void)
 		0x5321C0	public: static void * mmText::CreateLocFont(struct LocString const *,int)
 		0x532280	public: static void * mmText::CreateFont(char const *,int)
 		0x5322B0	public: static void mmText::DeleteFont(void *)
 		0x5322C0	public: static void * mmText::GetDC(class gfxBitmap *)
 		0x5322F0	public: static void mmText::ReleaseDC(void)
 		0x532310	public: static class gfxBitmap * mmText::CreateFitBitmap(char const *,void const *,int,int)
 		0x5324F0	public: void mmText::Draw(class gfxBitmap *,float,float,char const *,void const *)
 		0x532580	public: void mmText::Draw2(class gfxBitmap *,float,float,char const *,void const *,unsigned int)
 		0x532670	public: mmTextNode::mmTextNode(void)
 		0x5326C0	public: virtual mmTextNode::~mmTextNode(void)
 		0x532750	public: void mmTextNode::Init(int,int,int,int,int,int)
 		0x532840	public: void mmTextNode::Init(float,float,float,float,int,int)
 		0x532970	public: void mmTextNode::SetBGColor(class Vector4 &)
 		0x5329E0	public: void mmTextNode::SetFGColor(class Vector4 &)
 		0x532A40	public: void mmTextNode::SetHlColor(class Vector4 &)
 		0x532AA0	public: unsigned int mmTextNode::GetFGColor(void)
 		0x532AB0	public: void mmTextNode::SetEffects(int,int)
 		0x532AE0	public: int mmTextNode::GetEffects(int)
 		0x532B10	public: void mmTextNode::GetTextDimensions(void const *,struct LocString const *,float &,float &)
 		0x532C20	public: void mmTextNode::SetTextPosition(int,float,float)
 		0x532C70	public: int mmTextNode::AddText(void const *,struct LocString const *,int,float,float)
 		0x532D50	public: void mmTextNode::SetString(int,struct LocString const *)
 		0x532DB0	public: void mmTextNode::SetPosition(int,float,float)
 		0x532E20	public: void mmTextNode::Printf(char const *,...)
 		0x532E50	public: virtual void mmTextNode::Update(void)
 		0x532E80	public: void mmTextNode::RenderText(class gfxBitmap *,struct mmTextData *,int,unsigned int)
 		0x533170	public: virtual void mmTextNode::Cull(void)
 		0x533280	public: virtual void * mmTextNode::`scalar deleting destructor'(unsigned int)
 		0x5332B0	public: mmNumberFont::mmNumberFont(char *)
 		0x5332E0	public: mmNumberFont::~mmNumberFont(void)
 		0x533340	public: void mmNumberFont::LoadFont(char *,int,unsigned int)
 		0x5333B0	public: void mmNumberFont::LoadLocFont(char *,struct LocString *,int,unsigned int)
 		0x533420	public: mmNumber::mmNumber(void)
 		0x533440	public: virtual mmNumber::~mmNumber(void)
 		0x533450	public: void mmNumber::Init(class mmNumberFont *,float,float)
 		0x533470	public: void mmNumber::SetString(char *)
 		0x5334A0	public: void mmNumber::Printf(char const *,...)
 		0x5334C0	public: virtual void mmNumber::Update(void)
 		0x5334E0	public: virtual void mmNumber::Cull(void)
 		0x5335C0	nullsub_259
 		0x5335D0	public: virtual void * mmNumber::`scalar deleting destructor'(unsigned int)
 		0x533600	public: asMeshSetForm::asMeshSetForm(void)
 		0x533660	public: void asMeshSetForm::SetShape(char *,char *,bool,class Vector3 *)
 		0x533770	public: void asMeshSetForm::SetZRead(bool)
 		0x533790	public: void asMeshSetForm::SetZWrite(bool)
 		0x5337B0	public: void asMeshSetForm::EnableLighting(bool)
 		0x5337D0	public: void asMeshSetForm::EnableAlpha(bool)
 		0x5337F0	public: virtual void asMeshSetForm::Update(void)
 		0x533810	public: virtual void asMeshSetForm::Cull(void)
 		0x5339A0	public: virtual void * asMeshSetForm::`vector deleting destructor'(unsigned int)
 		0x5339D0	public: virtual asMeshSetForm::~asMeshSetForm(void)
 		0x5339E0	public: mmVehicleForm::mmVehicleForm(void)
 		0x533AA0	public: virtual mmVehicleForm::~mmVehicleForm(void)
 		0x533B50	private: void mmVehicleForm::LoadAllModLOD(char *)
 		0x533BF0	public: void mmVehicleForm::SetShape(char *,char *,char *,class Vector3 *)
 		0x534040	public: virtual void mmVehicleForm::Update(void)
 		0x534070	public: virtual void mmVehicleForm::Cull(void)
 		0x5343E0	nullsub_56
 		0x5343F0	public: virtual void * mmVehicleForm::`scalar deleting destructor'(unsigned int)
 		0x534450	public: void mmMouseSteerBar::Init(float,float,float *)
 		0x5344D0	public: virtual void mmMouseSteerBar::Update(void)
 		0x534500	public: virtual void mmMouseSteerBar::Cull(void)
 		0x534580	public: virtual void * mmMouseSteerBar::`scalar deleting destructor'(unsigned int)
 		0x5345B0	public: mmDamage::mmDamage(void)
 		0x5345C0	public: mmDamage::~mmDamage(void)
 		0x5345D0	public: void mmDamage::Init(class modStatic *)
 		0x5345E0	public: void mmDamage::Reset(int)
 		0x5345F0	public: void mmDamage::Apply(class Vector3 &,float)
 		0x534600	char * GetLocTime(float)
 		0x5346B0	int __stdcall MyLoadStringA(struct HINSTANCE__ *,unsigned int,char *,int)
 		0x534790	struct LocString * AngelReadString(unsigned int)
 		0x534850	public: class aiPath * aiMap::Path(int)
 		0x534880	public: class aiIntersection * aiMap::Intersection(int)
 		0x5348B0	public: class aiVehicleAmbient * aiMap::Vehicle(int)
 		0x5348F0	public: class aiPoliceOfficer * aiMap::Police(int)
 		0x534940	public: class aiRouteRacer * aiMap::Opponent(int)
 		0x534990	public: class aiCTFRacer * aiMap::CTFOpponent(int)
 		0x5349E0	public: class mcHookman * aiMap::Hookman(int)
 		0x534A30	public: class aiCableCar * aiMap::CableCar(int)
 		0x534A70	public: class aiSubway * aiMap::Subway(int)
 		0x534AB0	public: class aiPedestrian * aiMap::Pedestrian(int)
 		0x534AF0	public: class aiVehiclePlayer * aiMap::Player(int)
 		0x534B30	public: aiMap::aiMap(void)
 		0x534BB0	public: virtual aiMap::~aiMap(void)
 		0x534C10	public: void aiMap::Clean(void)
 		0x534F60	public: void aiMap::InitRouting(void)
 		0x534FC0	public: void aiMap::Init(char *,char *,char *,struct dgStatePack const &,int,class vehCar * *,bool)
 		0x535DF0	public: void aiMap::SaveBinary(char *,char *)
 		0x535EE0	public: void aiMap::ReadBinary(char *,char *)
 		0x5364A0	private: void aiMap::MapRoadToRooms(class aiPath *,enum aiMapCompTypes)
 		0x536A30	public: virtual void aiMap::Reset(void)
 		0x536E50	public: virtual void aiMap::Update(void)
 		0x537410	private: void aiMap::StopRoadTraffic(bool)
 		0x5374E0	public: virtual void aiMap::UpdatePaused(void)
 		0x5374F0	public: virtual void aiMap::Cull(void)
 		0x537500	public: void aiMap::DrawNextVisibleAmbient(void)
 		0x537510	public: void aiMap::DrawX(class Vector3 &)
 		0x537520	public: void aiMap::AllwaysGreen(void)
 		0x537560	public: void aiMap::AllwaysRed(void)
 		0x5375A0	public: void aiMap::DrawAppRoads(void)
 		0x5375C0	public: void aiMap::DrawMap(void)
 		0x5375E0	public: void aiMap::DrawPathIds(void)
 		0x537600	public: int aiMap::MapComponentType(int,int *)
 		0x537680	public: int aiMap::MapComponent(class Vector3 const &,short *,short *,short)
 		0x5377B0	public: int aiMap::PositionToAIMapComp(class Vector3 const &,short *,short *,short *,short)
 		0x537AA0	public: int aiMap::MapComponent(class Vector3 const &,short *,short *,short,short)
 		0x537C70	public: int aiMap::CoreMapComponent(class Vector3 const &,short *,short *,short,short)
 		0x537E00	public: int aiMap::DetermineRoadPosInfo(class Matrix34 const &,class aiRailSet *,short *,float *,short *,float *,int,int)
 		0x537F30	public: int aiMap::FindAmbAppRoad(int)
 		0x537F60	public: int aiMap::FindPedAppRoad(int)
 		0x537F90	public: class aiPath * aiMap::PredictIntersectionPath(int,class Matrix34 const &,int,bool *)
 		0x538280	public: class aiPath * aiMap::GetPathFromID(int)
 		0x5382C0	public: class aiPath * aiMap::PredictAmbIntersectionPath(int,class Matrix34 const &)
 		0x538530	public: class aiPath * aiMap::PredictAmbFreewayIntersectionPath(int,class Matrix34 const &)
 		0x538840	public: void aiMap::Dump(void)
 		0x538960	private: int aiMap::NumCars(int,float,float)
 		0x538990	private: int aiMap::FindRoad(class CArrayList *,int)
 		0x5389D0	private: int aiMap::FindInt(short *,int,int)
 		0x538A10	public: int aiMap::ChooseNextRandomLink(class aiRailSet *)
 		0x538BD0	public: int aiMap::ChooseNextLeftStraightLink(class aiRailSet *)
 		0x538EC0	public: int aiMap::ChooseNextRightLink(class aiRailSet *)
 		0x538FA0	public: int aiMap::ChooseNextRightStraightLink(class aiRailSet *)
 		0x5392B0	public: int aiMap::ChooseNextStraightLink(class aiRailSet *)
 		0x5396A0	public: int aiMap::ChooseStraightLinkAt4Way(class aiRailSet *)
 		0x539750	public: int aiMap::ChooseNextLaneLink(class aiRailSet *)
 		0x539870	public: int aiMap::ChooseNextFreewayLink(class aiRailSet *)
 		0x5399A0	public: int aiMap::ChooseNextRightStraightFreewayLink(class aiRailSet *)
 		0x539A20	private: void aiMap::AdjustPedestrians(int,int,int)
 		0x539CF0	public: void aiMap::ClearPeds(class aiPath *)
 		0x539D30	public: void aiMap::AddPedestrian(class aiPedestrian *)
 		0x539D70	public: void aiMap::RemovePedestrian(class aiPedestrian *)
 		0x539DD0	private: void aiMap::AdjustAmbients(int,int,int)
 		0x53A5B0	public: void aiMap::AddAmbient(class aiVehicleSpline *)
 		0x53A600	public: void aiMap::RemoveAmbient(class aiVehicleSpline *)
 		0x53A680	public: class aiPath * aiMap::DetRdSegBetweenInts(class aiIntersection *,class aiIntersection *,bool *)
 		0x53A730	public: class aiPath * aiMap::DetRdSegBetweenInts(int,int)
 		0x53A760	public: int aiMap::GoodRoadForCopStartPos(int)
 		0x53A7A0	public: void aiMap::CalcRoute(class Matrix34 const &,class Vector3 const &,class Vector3 const &,short *,short *,short,short,bool)
 		0x53B560	public: void aiMap::AddRoutingNode(int)
 		0x53B5D0	public: void aiMap::RemoveRoutingNode(int)
 		0x53B640	public: int aiMap::AddPlayer(class vehCar *)
 		0x53B700	public: int aiMap::RemovePlayer(class vehCar *)
 		0x53B7B0	public: void aiMap::SetWaypoints(class Vector4 *,int,int)
 		0x53B860	public: void aiMap::DrawFinalCheckPoint(void)
 		0x53B870	public: void aiMap::TestProbes(int)
 		0x53BC70	public: virtual void * aiMap::`scalar deleting destructor'(unsigned int)
 		0x53BCA0	public: void * aiVehicleAmbient::`vector deleting destructor'(unsigned int)
 		0x53BD00	public: void * aiPoliceOfficer::`vector deleting destructor'(unsigned int)
 		0x53BD60	public: void * aiRouteRacer::`vector deleting destructor'(unsigned int)
 		0x53BDC0	public: void * aiPedestrian::`vector deleting destructor'(unsigned int)
 		0x53BE20	public: void * mcHookman::`vector deleting destructor'(unsigned int)
 		0x53BE80	public: void * CArrayList::`vector deleting destructor'(unsigned int)
 		0x53BEE0	public: void * aiSubway::`vector deleting destructor'(unsigned int)
 		0x53BF40	public: void * aiCableCar::`vector deleting destructor'(unsigned int)
 		0x53BFA0	public: virtual void * aiCTFRacer::`vector deleting destructor'(unsigned int)
 		0x53C000	public: class aiPath * aiIntersection::Road(int)
 		0x53C030	public: CArrayList::CArrayList(void)
 		0x53C040	public: aiTrafficLightSet::aiTrafficLightSet(class aiIntersection *)
 		0x53C180	public: void aiTrafficLightSet::SetFourWay(void)
 		0x53C440	public: virtual aiTrafficLightSet::~aiTrafficLightSet(void)
 		0x53C460	public: virtual void aiTrafficLightSet::Reset(void)
 		0x53C4B0	public: virtual void aiTrafficLightSet::Update(void)
 		0x53C6F0	public: virtual int aiTrafficLightInstance::Init(char *,class Vector3 &,class Vector3 &,int,char *)
 		0x53C960	public: virtual void aiTrafficLightInstance::Draw(int)
 		0x53CA70	public: virtual void aiTrafficLightInstance::DrawGlow(void)
 		0x53CD20	public: virtual void * aiTrafficLightSet::`scalar deleting destructor'(unsigned int)
 		0x53CD50	public: virtual unsigned int aiTrafficLightInstance::SizeOf(void)
 		0x53CD60	public: aiPedAudio::aiPedAudio(void)
 		0x53CD80	public: virtual aiPedAudio::~aiPedAudio(void)
 		0x53CD90	public: bool aiPedAudio::LoadFemaleVoices(char *,bool)
 		0x53CE00	public: bool aiPedAudio::LoadMaleVoices(char *,bool)
 		0x53CE70	public: static void aiPedAudio::SetCSVCatString(char *)
 		0x53CEA0	public: static void aiPedAudio::LoadNumFemaleChoices(char *)
 		0x53CEE0	public: static void aiPedAudio::LoadNumMaleChoices(char *)
 		0x53D040	public: aiRouteRacer::aiRouteRacer(void)
 		0x53D050	public: aiRouteRacer::~aiRouteRacer(void)
 		0x53D060	public: void aiRouteRacer::Init(int,char *)
 		0x53D390	public: void aiRouteRacer::Reset(void)
 		0x53D3B0	public: void aiRouteRacer::Update(void)
 		0x53D4B0	private: void aiRouteRacer::DriveRoute(void)
 		0x53D6B0	private: void aiRouteRacer::Disabled(void)
 		0x53D6E0	public: int aiRouteRacer::Finished(void)
 		0x53D900	public: void aiRouteRacer::DrawRouteThroughTraffic(void)
 		0x53D910	public: aiPoliceOfficer::aiPoliceOfficer(void)
 		0x53D920	public: aiPoliceOfficer::~aiPoliceOfficer(void)
 		0x53D930	public: void aiPoliceOfficer::Init(int)
 		0x53DAA0	public: void aiPoliceOfficer::Reset(void)
 		0x53DBF0	public: void aiPoliceOfficer::StartSiren(void)
 		0x53DC40	public: void aiPoliceOfficer::StopSiren(void)
 		0x53DC70	public: void aiPoliceOfficer::Update(void)
 		0x53DFD0	private: void aiPoliceOfficer::DetectPerpetrator(void)
 		0x53E2A0	private: int aiPoliceOfficer::Fov(class vehCar *)
 		0x53E360	private: int aiPoliceOfficer::Speeding(class vehCar *)
 		0x53E370	private: int aiPoliceOfficer::Collision(class vehCar *)
 		0x53E390	private: int aiPoliceOfficer::HitMe(class vehCar *)
 		0x53E3B0	private: int aiPoliceOfficer::Stopped(class vehCar *)
 		0x53E3E0	private: int aiPoliceOfficer::IsPerpACop(class vehCar *)
 		0x53E3F0	private: int aiPoliceOfficer::OffRoad(class vehCar *)
 		0x53E400	public: int aiPoliceOfficer::InPersuit(void)
 		0x53E410	private: void aiPoliceOfficer::FollowPerpetrator(void)
 		0x53E580	private: void aiPoliceOfficer::ApprehendPerpetrator(void)
 		0x53E700	private: void aiPoliceOfficer::Barricade(void)
 		0x53E710	private: void aiPoliceOfficer::Push(void)
 		0x53EA60	private: void aiPoliceOfficer::Block(void)
 		0x53F170	public: void aiPoliceOfficer::PerpEscapes(bool)
 		0x53F1E0	public: void aiPoliceOfficer::DrawId(void)
 		0x53F1F0	public: void aiPoliceOfficer::DrawRouteThroughTraffic(void)
 		0x53F320	public: aiVehiclePlayer::aiVehiclePlayer(void)
 		0x53F340	public: aiVehiclePlayer::~aiVehiclePlayer(void)
 		0x53F350	public: void aiVehiclePlayer::Attach(class vehCar *)
 		0x53F360	public: virtual void aiVehiclePlayer::Reset(void)
 		0x53F420	public: virtual void aiVehiclePlayer::Update(void)
 		0x53F540	public: virtual int aiVehiclePlayer::CurrentRoadIdx(class aiPath * *,bool * const,int *)
 		0x53F5B0	public: virtual int aiVehiclePlayer::CurrentRdVert(void)
 		0x53F5C0	public: virtual void aiVehiclePlayer::DrawId(void)
 		0x53F5D0	public: virtual int aiObstacle::InAccident(void)
 		0x53F5E0	public: virtual float aiObstacle::BreakThreshold(void)
 		0x53F5F0	public: virtual int aiObstacle::Drivable(void)
 		0x53F600	public: virtual int aiVehiclePlayer::Type(void)
 		0x53F610	public: virtual float aiVehiclePlayer::Speed(void)
 		0x53F620	public: virtual void aiVehiclePlayer::Position(class Vector3 &)
 		0x53F650	public: virtual class Matrix34 & aiVehiclePlayer::GetMatrix(void)
 		0x53F660	public: virtual float aiVehiclePlayer::FrontBumperDistance(void)
 		0x53F680	public: virtual float aiVehiclePlayer::BackBumperDistance(void)
 		0x53F6A0	public: virtual float aiVehiclePlayer::LSideDistance(void)
 		0x53F6C0	public: virtual float aiVehiclePlayer::RSideDistance(void)
 		0x53F6E0	public: virtual int aiVehiclePlayer::CurrentLane(void)
 		0x53F6F0	public: virtual int aiVehiclePlayer::CurrentRoadId(void)
 		0x53F700	public: aiCableCar::aiCableCar(void)
 		0x53F780	public: aiCableCar::~aiCableCar(void)
 		0x53F7E0	public: void aiCableCar::Init(char *,int,int,short)
 		0x53F990	public: virtual void aiCableCar::Reset(void)
 		0x53FBD0	public: virtual void aiCableCar::Update(void)
 		0x53FCD0	private: bool aiCableCar::DetermineNextLink(class aiPath *,class aiPath * *,short,short *)
 		0x53FF50	private: void aiCableCar::SolvePositionAndOrientation(void)
 		0x540580	private: void aiCableCar::SolveVelocity(void)
 		0x5407B0	private: bool aiCableCar::CheckForObstacles(float *)
 		0x540A20	private: bool aiCableCar::OkayToEnterIntersection(float)
 		0x540B90	private: float aiCableCar::DistanceToIntersection(void)
 		0x540BF0	private: void aiCableCar::SolveRailType(void)
 		0x5410E0	public: virtual int aiCableCar::CurrentRoadIdx(class aiPath * *,bool * const,int *)
 		0x5411F0	public: virtual int aiCableCar::CurrentRdVert(void)
 		0x541210	private: void aiCableCar::UpdateObstacleMap(void)
 		0x5414D0	public: void aiCableCar::DetermineSister(void)
 		0x5415A0	public: virtual void aiCableCar::DrawId(void)
 		0x5415B0	public: virtual class Matrix34 const & aiCableCarInstance::GetMatrix(class Matrix34 &)
 		0x5415C0	public: virtual void aiCableCarInstance::SetMatrix(class Matrix34 const &)
 		0x5415E0	public: virtual class Vector3 const & aiCableCarInstance::GetVelocity(void)
 		0x541650	public: virtual class Vector3 const & aiCableCarInstance::GetPosition(void)
 		0x541660	public: virtual unsigned int aiCableCarInstance::SizeOf(void)
 		0x541670	public: virtual void aiCableCarInstance::ImpactCB(class dgHitBangerInstance *)
 		0x541680	public: virtual void aiCableCarInstance::Draw(int)
 		0x541770	public: class Vector3 Vector3::operator%(class Vector3 const &)const 
 		0x5417D0	public: virtual int aiCableCar::Type(void)
 		0x5417E0	public: virtual float aiCableCar::Speed(void)
 		0x5417F0	public: virtual int aiCableCar::CurrentLane(void)
 		0x541800	public: virtual float aiCableCar::FrontBumperDistance(void)
 		0x541810	public: virtual float aiCableCar::BackBumperDistance(void)
 		0x541820	public: virtual float aiCableCar::LSideDistance(void)
 		0x541830	public: virtual float aiCableCar::RSideDistance(void)
 		0x541840	public: virtual void aiCableCar::Position(class Vector3 &)
 		0x541860	public: virtual class Matrix34 & aiCableCar::GetMatrix(void)
 		0x541870	public: virtual int aiCableCar::CurrentRoadId(void)
 		0x541880	public: dgUnhitBangerInstance::dgUnhitBangerInstance(void)
 		0x5418A0	public: dgUnhitYBangerInstance::~dgUnhitYBangerInstance(void)
 		0x5418B0	public: dgUnhitBangerInstance::~dgUnhitBangerInstance(void)
 		0x5418C0	nullsub_245
 		0x5418D0	public: aiSubway::aiSubway(void)
 		0x5419F0	public: aiSubway::~aiSubway(void)
 		0x541A80	public: void aiSubway::Init(char *,int,int,int,int,int,class aiSubway *,class aiSubway *)
 		0x541C50	public: virtual void aiSubway::Reset(void)
 		0x541F60	public: virtual void aiSubway::Update(void)
 		0x542060	private: bool aiSubway::DetermineNextLink(class aiPath *,class aiPath * *)
 		0x542160	private: void aiSubway::SolvePositionAndOrientation(void)
 		0x5427B0	private: void aiSubway::SolveVelocity(void)
 		0x5429A0	private: void aiSubway::ReverseDirection(void)
 		0x542A20	private: bool aiSubway::OkayToEnterIntersection(float)
 		0x542AF0	private: float aiSubway::DistanceToIntersection(void)
 		0x542B90	private: void aiSubway::SolveRailType(void)
 		0x5434F0	public: virtual int aiSubway::CurrentRoadIdx(class aiPath * *,bool * const,int *)
 		0x543600	public: virtual int aiSubway::CurrentRdVert(void)
 		0x543620	private: void aiSubway::UpdateObstacleMap(void)
 		0x543850	private: void aiSubway::ComputeXZCurve(class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &)
 		0x543A20	private: void aiSubway::SolveXZCurve(class Vector3 &,class Vector3 &,float)
 		0x543AD0	public: virtual void aiSubway::DrawId(void)
 		0x543AE0	public: virtual class Matrix34 const & aiSubwayInstance::GetMatrix(class Matrix34 &)
 		0x543AF0	public: virtual void aiSubwayInstance::SetMatrix(class Matrix34 const &)
 		0x543B10	public: virtual class Vector3 const & aiSubwayInstance::GetVelocity(void)
 		0x543B70	public: virtual class Vector3 const & aiSubwayInstance::GetPosition(void)
 		0x543B80	public: virtual unsigned int aiSubwayInstance::SizeOf(void)
 		0x543B90	public: virtual void aiSubwayInstance::ImpactCB(class dgHitBangerInstance *)
 		0x543BA0	public: virtual void aiSubwayInstance::Draw(int)
 		0x543C90	public: virtual int aiSubway::Type(void)
 		0x543CA0	public: virtual float aiSubway::Speed(void)
 		0x543CB0	public: virtual int aiSubway::CurrentLane(void)
 		0x543CC0	public: virtual float aiSubway::FrontBumperDistance(void)
 		0x543CD0	public: virtual float aiSubway::BackBumperDistance(void)
 		0x543CE0	public: virtual float aiSubway::LSideDistance(void)
 		0x543CF0	public: virtual float aiSubway::RSideDistance(void)
 		0x543D00	public: virtual void aiSubway::Position(class Vector3 &)
 		0x543D20	public: virtual class Matrix34 & aiSubway::GetMatrix(void)
 		0x543D30	public: virtual int aiSubway::CurrentRoadId(void)
 		0x543D40	public: CArrayList::~CArrayList(void)
 		0x543D50	public: void CArrayList::Append(int)
 		0x543DB0	public: void CArrayList::SaveBinary(class Stream *)
 		0x543DE0	public: void CArrayList::ReadBinary(class Stream *)
 		0x543E40	public: aiPath::aiPath(int)
 		0x543EE0	public: aiPath::~aiPath(void)
 		0x543EF0	public: void aiPath::Reset(void)
 		0x543F90	public: void aiPath::ResetObstacles(void)
 		0x543FC0	public: void aiPath::UpdateAmbients(void)
 		0x544150	public: void aiPath::UpdatePedestrians(void)
 		0x544220	public: void aiPath::ResetVehicleReactTicks(int)
 		0x544290	public: float aiPath::SidewalkSubSectionLength(int,int,short)
 		0x544300	public: class Vector3 & aiPath::SidewalkVertice(int,short)
 		0x544350	public: void aiPath::SaveBinary(class Stream *)
 		0x544770	public: void aiPath::ReadBinary(class Stream *)
 		0x545230	public: void aiPath::ReadShortcut(class Stream *,int)
 		0x545D00	public: void aiPath::ReverseDirection(void)
 		0x5460A0	public: void aiPath::SetCullroom(void)
 		0x5461D0	public: void aiPath::AddBangersToObsMap(void)
 		0x546380	public: void aiPath::InitRoadTurns(void)
 		0x546BE0	public: void aiPath::CalcRoadTurns(class Vector3 &,bool)
 		0x547060	public: void aiPath::AddVehicle(class aiObstacle *,int,int)
 		0x5470B0	public: void aiPath::RemoveVehicle(class aiObstacle *,int,int)
 		0x547140	public: void aiPath::AddBanger(class aiObstacle *,int,int)
 		0x547190	public: void aiPath::RemoveBanger(class aiObstacle *,int,int)
 		0x547220	public: void aiPath::AddPedestrian(class aiObstacle *,int,int)
 		0x547270	public: void aiPath::RemovePedestrian(class aiObstacle *,int,int)
 		0x547300	public: void aiPath::AllwaysStop(int)
 		0x547320	public: void aiPath::AllwaysGo(int)
 		0x547340	public: float aiPath::CenterLength(int,int)
 		0x547360	public: float aiPath::SubSectionLength(int,int,int)
 		0x5473A0	public: float aiPath::GetHeading(float,int,int)
 		0x5474E0	public: float aiPath::SubSectionDist(float,int,int)
 		0x5475D0	public: int aiPath::CenterIndex(float)
 		0x547660	public: void aiPath::Position(float,class Vector3 &,int,int)
 		0x547670	public: void aiPath::CenterPosition(float,class Vector3 &)
 		0x547740	public: int aiPath::Index(float,int,int)
 		0x547820	public: int aiPath::Index(class Vector3 const &)
 		0x547900	public: int aiPath::Lane(class Vector3 &,int)
 		0x547A50	public: char aiPath::RemAmbPlayer(int)
 		0x547AB0	public: char aiPath::AddAmbPlayer(int)
 		0x547B10	public: char aiPath::RemPedPlayer(int)
 		0x547B70	public: char aiPath::AddPedPlayer(int)
 		0x547BD0	public: void aiPath::ClearPeds(void)
 		0x547C00	public: void aiPath::ClearAmbients(void)
 		0x547DC0	public: void aiPath::DetermineRoadPosInfo(class Matrix34 const &,short *,float *,short *,float *,short *)
 		0x547FA0	public: void aiPath::RoadDistance(class Vector3 const &,short *,float *,short,float *,int)
 		0x548100	public: int aiPath::IsSharpTurn(int,bool)
 		0x548160	public: int aiPath::SharpTurnVertIndex(int,bool)
 		0x5481A0	public: float aiPath::SharpTurnSetback(int,bool)
 		0x5481D0	public: float aiPath::SharpTurnAngle(int,bool)
 		0x548200	public: float aiPath::SharpTurnDir(int,bool)
 		0x548230	public: float aiPath::SharpTurnRadius(int,bool)
 		0x548260	public: class Vector3 & aiPath::SharpTurnCenter(int,bool)
 		0x548290	public: class Vector3 & aiPath::SharpTurnIntersection(int,bool)
 		0x5482C0	public: class Vector3 & aiPath::SharpTurnStartDir(int,bool)
 		0x5482F0	public: class Vector3 & aiPath::SharpTurnEndDir(int,bool)
 		0x548320	public: bool aiPath::Direction(class Matrix34 const &)
 		0x548370	public: int aiPath::IsPosOnRoad(class Vector3 const &,float,float *)
 		0x5485E0	public: int aiPath::RoadVertice(class Vector3 const &,int)
 		0x548780	public: int aiPath::RoadVertice(class Vector3 const &,int,int)
 		0x548850	public: float aiPath::CenterDist(class Vector3 const &)
 		0x548900	public: int aiPath::CenterDistance(class Vector3 const &,short *,float *,float *)
 		0x548A30	public: void aiPath::SubSectionPt(class Vector3 &,int,int,float,int)
 		0x548AD0	public: void aiPath::SubSectionDir(class Vector3 &,int,float,int)
 		0x548B70	public: void aiPath::IntersectionEntryPt(class Vector3 &,int,float,int)
 		0x548CC0	public: void aiPath::IntersectionEntryVector(class Vector3 &,float,int)
 		0x548D50	public: void aiPath::IntersectionExitVector(class Vector3 &,float,int)
 		0x548DE0	public: int aiPath::NumVehiclesAfterDist(int,float,int)
 		0x548E70	public: void aiPath::PopAmbVehicle(class aiVehicleSpline *,int,int)
 		0x549060	public: void aiPath::PushAmbVehicle(class aiVehicleSpline *,int,int)
 		0x5491C0	public: void aiPath::AddAmbVehicle(class aiVehicleSpline *,int,float,int)
 		0x549540	public: int aiPath::RemoveAmbVehicle(class aiVehicleSpline *,int,int)
 		0x549770	public: int aiPath::RoadCapacity(class aiVehicleSpline *,int,int)
 		0x5498D0	public: void aiPath::AddPedestrian(class aiPedestrian *)
 		0x549910	public: void aiPath::RemovePedestrian(class aiPedestrian *)
 		0x549980	public: bool aiPath::HasCableCarLine(int)
 		0x5499B0	public: bool aiPath::HasSubwayLine(int)
 		0x5499E0	public: aiIntersection::aiIntersection(int)
 		0x549A00	public: aiIntersection::~aiIntersection(void)
 		0x549A40	public: void aiIntersection::Init(void)
 		0x549B20	public: void aiIntersection::Reset(void)
 		0x549B40	public: void aiIntersection::AddRoad(class aiPath *)
 		0x549BB0	public: void aiIntersection::SaveBinary(class Stream *)
 		0x549C20	public: void aiIntersection::ReadBinary(class Stream *)
 		0x549D60	public: int aiIntersection::NumSources(void)
 		0x549D90	public: int aiIntersection::NumSinks(void)
 		0x549DD0	public: void aiIntersection::SetFourWay(void)
 		0x549DF0	public: void aiIntersection::Dump(void)
 		0x549E40	public: void aiIntersection::CreateRoadMap(void)
 		0x54A010	public: int aiIntersection::NumOneWays(void)
 		0x54A030	public: class aiPath * aiIntersection::Path(int)
 		0x54A060	public: int aiIntersection::NumAvailSinks(class aiPath *)
 		0x54A0B0	public: void aiIntersection::AddVehicle(class aiObstacle *)
 		0x54A0D0	public: void aiIntersection::RemoveVehicle(class aiObstacle *)
 		0x54A110	public: void aiIntersection::AddBanger(class aiObstacle *)
 		0x54A130	public: void aiIntersection::RemoveBanger(class aiObstacle *)
 		0x54A170	public: void aiIntersection::AddBangersToObsMap(void)
 		0x54A220	public: bool aiIntersection::IsCableCarStart(int *,short *)
 		0x54A2B0	public: bool aiIntersection::IsSubwayStart(int *,int *,int *)
 		0x54A340	public: bool aiIntersection::IsSubwayEnd(int *)
 		0x54A3C0	public: void aiIntersection::AddToStopSignCntl(class aiVehicle *)
 		0x54A400	public: void aiIntersection::RemoveFromStopSignCntl(class aiVehicle *)
 		0x54A460	public: void aiIntersection::RemoveTotalFromStopSignCntl(class aiVehicle *)
 		0x54A4E0	public: bool aiIntersection::StopSignOkayToGo(class aiVehicle *)
 		0x54A5A0	public: void aiIntersection::StopSources(int)
 		0x54A600	public: mcHookman::mcHookman(void)
 		0x54A610	public: mcHookman::~mcHookman(void)
 		0x54A620	public: void mcHookman::Init(int,char *)
 		0x54A9F0	public: void mcHookman::Reset(void)
 		0x54AA10	public: void mcHookman::Update(void)
 		0x54AB40	private: void mcHookman::DriveCircuit(void)
 		0x54AC80	private: void mcHookman::DriveToHideout(void)
 		0x54AE10	private: void mcHookman::ReturnToCircuit(void)
 		0x54AF70	public: void mcHookman::DrawRouteThroughTraffic(void)
 		0x54AF80	j_nullsub_246
 		0x54AF90	nullsub_246
 		0x54AFA0	public: aiPedestrian::aiPedestrian(void)
 		0x54B0C0	public: aiPedestrian::~aiPedestrian(void)
 		0x54B0D0	public: void aiPedestrian::Init(char *,int,int)
 		0x54B4D0	aiPedestrian_IsWoman
 		0x54B540	aiPedestrian_AreStringsEqual
 		0x54B5C0	public: void aiPedestrian::Reset(class aiPath *,int)
 		0x54B9C0	public: void aiPedestrian::Update(void)
 		0x54BFA0	private: void aiPedestrian::PreCrossStreet(void)
 		0x54C4F0	private: void aiPedestrian::CrossStreet(void)
 		0x54C6F0	private: void aiPedestrian::WaitCrossStreet(void)
 		0x54CCC0	private: int aiPedestrian::Accident(void)
 		0x54CDB0	private: void aiPedestrian::Wander(void)
 		0x54D100	private: void aiPedestrian::Anticipate(void)
 		0x54D8D0	private: void aiPedestrian::Avoid(float *)
 		0x54E650	private: float aiPedestrian::TimeToCollision(float)
 		0x54E680	private: int aiPedestrian::DetectPlayerForwardCollision(float *,float *)
 		0x54E8C0	private: int aiPedestrian::DetectPlayerAnticipate(float *,float *)
 		0x54EAE0	private: float aiPedestrian::RoadDistance(void)
 		0x54F1D0	private: void aiPedestrian::SolveRoadSegment(float)
 		0x54F310	private: class aiPath * aiPedestrian::SetNextRoad(void)
 		0x54F340	private: int aiPedestrian::UpcomingAccident(void)
 		0x54F390	private: class aiPath * aiPedestrian::PickNextRdSeg(void)
 		0x54F620	private: class aiPath * aiPedestrian::GetRoadToRight(void)
 		0x54F6A0	private: class aiPath * aiPedestrian::GetRoadToLeft(void)
 		0x54F720	private: int aiPedestrian::DetectPlayerCollision(float *)
 		0x54F800	private: int aiPedestrian::DetectBangerCollision(class lvlInstance * *,float *)
 		0x54FA00	private: int aiPedestrian::DetectPedCollision(float,class aiPedestrian * *,float *)
 		0x54FDE0	private: void aiPedestrian::AvoidPlayer(class Vector3 &,float)
 		0x54FE50	private: void aiPedestrian::AvoidBanger(class lvlInstance *,float)
 		0x54FEC0	private: void aiPedestrian::AvoidPedCollision(class aiPedestrian *,float)
 		0x54FF90	private: void aiPedestrian::AvoidObstacle(class Vector3 const &,float)
 		0x550400	private: void aiPedestrian::SolveTargetPoint(float)
 		0x5504A0	private: void aiPedestrian::CalcCurve(int,int,float)
 		0x5509D0	private: void aiPedestrian::ComputeCurve(class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &)
 		0x550BA0	private: void aiPedestrian::SolvePosition(class Vector3 &,float)
 		0x550BF0	public: void aiPedestrian::Reset(void)
 		0x550C00	public: void aiPedestrian::Stop(void)
 		0x550C20	public: void aiPedestrian::Go(void)
 		0x550C40	public: void aiPedestrian::Dump(void)
 		0x550DE0	public: void aiPedestrian::QuickDump(void)
 		0x550EA0	public: void aiPedestrian::ReplayDebug(void)
 		0x550EB0	public: void aiPedestrian::DrawDebug(void)
 		0x550EC0	public: aiPoliceForce::aiPoliceForce(void)
 		0x550EE0	public: aiPoliceForce::~aiPoliceForce(void)
 		0x550EF0	public: void aiPoliceForce::Reset(void)
 		0x550F30	public: void aiPoliceForce::Update(void)
 		0x550F40	public: int aiPoliceForce::Find(class vehCar *,class vehCar *)
 		0x550FA0	public: int aiPoliceForce::RegisterPerp(class vehCar *,class vehCar *)
 		0x551040	public: int aiPoliceForce::UnRegisterCop(class vehCar *,class vehCar *)
 		0x551120	public: int aiPoliceForce::State(class vehCar *,class vehCar *,float)
 		0x551340	public: aiVehicleAmbient::aiVehicleAmbient(void)
 		0x551370	public: aiVehicleAmbient::~aiVehicleAmbient(void)
 		0x551380	public: void aiVehicleAmbient::Init(char *,int)
 		0x551520	public: virtual void aiVehicleAmbient::Reset(void)
 		0x551600	public: virtual void aiVehicleAmbient::Update(void)
 		0x551950	public: virtual void aiVehicleAmbient::ReplayDebug(void)
 		0x5519C0	public: virtual void aiVehicleAmbient::Impact(int)
 		0x551A60	public: virtual void aiVehicleAmbient::DrawId(void)
 		0x551A70	public: void aiVehicleAmbient::DrawBBox(short)
 		0x551A80	public: void aiVehicleAmbient::Dump(void)
 		0x551BE0	public: virtual int aiVehicleSpline::CurrentLane(void)
 		0x551BF0	public: virtual int aiVehicleSpline::CurrentRoadId(void)
 		0x551C00	public: virtual float aiVehicleSpline::FrontBumperDistance(void)
 		0x551C10	public: virtual float aiVehicleSpline::BackBumperDistance(void)
 		0x551C20	public: virtual float aiVehicleSpline::LSideDistance(void)
 		0x551C30	public: virtual float aiVehicleSpline::RSideDistance(void)
 		0x551C40	public: virtual void aiVehicleSpline::Position(class Vector3 &)
 		0x551C70	public: virtual float aiVehicleSpline::Speed(void)
 		0x551C80	public: virtual class Matrix34 & aiVehicleSpline::GetMatrix(void)
 		0x551C90	public: virtual class AudImpact * aiVehicleSpline::GetAudImpactPtr(void)
 		0x551CA0	public: virtual void aiVehicleSpline::PlayHorn(float,float)
 		0x551CB0	public: virtual void aiVehicleSpline::StopVoice(void)
 		0x551CC0	public: virtual int aiVehicleAmbient::Type(void)
 		0x551D90	public: aiVehicleInstance::aiVehicleInstance(class aiVehicleSpline *,char *)
 		0x552010	private: bool aiVehicleInstance::InitBreakable(char const *,char const *,int)
 		0x552100	public: virtual void aiVehicleInstance::Reset(void)
 		0x552110	public: void aiVehicleInstance::SetColor(void)
 		0x552160	public: virtual void aiVehicleInstance::Draw(int)
 		0x552870	public: void aiVehicleInstance::DrawPart(class modStatic &,class Matrix34 const &,class modShader *,int)
 		0x552930	public: virtual void aiVehicleInstance::DrawGlow(void)
 		0x552CB0	public: virtual void aiVehicleInstance::DrawReflected(float)
 		0x552CC0	public: virtual void aiVehicleInstance::DrawShadow(void)
 		0x552F30	public: virtual void aiVehicleInstance::DrawShadowMap(void)
 		0x552F40	public: virtual class phBound const * aiVehicleInstance::GetBound(int)
 		0x552F50	public: virtual class dgPhysEntity * aiVehicleInstance::GetEntity(void)
 		0x552F80	public: virtual void aiVehicleInstance::Detach(void)
 		0x552FB0	public: virtual class dgPhysEntity * aiVehicleInstance::AttachEntity(void)
 		0x553010	public: virtual void aiVehicleInstance::SetMatrix(class Matrix34 const &)
 		0x553020	public: virtual class Matrix34 const & aiVehicleInstance::GetMatrix(class Matrix34 &)
 		0x553030	public: virtual class Vector3 const & aiVehicleInstance::GetPosition(void)
 		0x553060	public: virtual unsigned int aiVehicleInstance::SizeOf(void)
 		0x553070	public: aiVehicleActive::aiVehicleActive(void)
 		0x5531B0	public: virtual aiVehicleActive::~aiVehicleActive(void)
 		0x553290	public: void aiVehicleActive::Reset(void)
 		0x5532A0	public: static void aiVehicleActive::Impact(class aiVehicleActive *,struct ImpactCBData *)
 		0x553430	public: virtual class lvlInstance * aiVehicleActive::GetInst(void)
 		0x553440	public: void aiVehicleActive::Attach(class aiVehicleInstance *)
 		0x553690	public: virtual void aiVehicleActive::DetachMe(void)
 		0x5536B0	public: void aiVehicleActive::Detach(void)
 		0x553890	public: virtual void aiVehicleActive::Update(void)
 		0x553960	public: virtual void aiVehicleActive::PostUpdate(void)
 		0x5539E0	public: int aiVehicleActive::BottomedOut(void)
 		0x553A20	public: virtual bool aiVehicleActive::RequiresTerrainCollision(void)
 		0x553B20	public: void aiVehicleActive::UpdateDamage(void)
 		0x553B30	public: aiVehicleManager::aiVehicleManager(void)
 		0x553C20	public: virtual aiVehicleManager::~aiVehicleManager(void)
 		0x553CE0	public: void aiVehicleManager::Init(char *)
 		0x553D60	public: virtual void aiVehicleManager::Reset(void)
 		0x553DC0	public: class aiVehicleActive * aiVehicleManager::Attach(class aiVehicleInstance *)
 		0x553E30	public: void aiVehicleManager::Detach(class aiVehicleActive *)
 		0x553EA0	public: virtual void aiVehicleManager::Update(void)
 		0x553F80	public: class aiVehicleData * aiVehicleInstance::GetData(void)
 		0x553FA0	public: int aiVehicleManager::AddVehicleDataEntry(char *)
 		0x5541E0	public: void aiVehicleManager::SaveEntry(void)
 		0x554330	public: virtual void * aiVehicleActive::`scalar deleting destructor'(unsigned int)
 		0x554360	public: virtual vehWheelCheap::~vehWheelCheap(void)
 		0x554370	public: virtual void * aiVehicleManager::`scalar deleting destructor'(unsigned int)
 		0x5543A0	public: virtual aiVehicleData::~aiVehicleData(void)
 		0x5543B0	public: virtual class phInertialCS * aiVehicleActive::GetICS(void)
 		0x5543C0	public: aiCTFRacer::aiCTFRacer(void)
 		0x554410	public: virtual aiCTFRacer::~aiCTFRacer(void)
 		0x554470	public: void aiCTFRacer::Init(int,char *)
 		0x554510	public: void aiCTFRacer::Reset(void)
 		0x554550	public: void aiCTFRacer::DropFlag(int,float const *)
 		0x554580	public: void aiCTFRacer::Update(void)
 		0x554620	public: void aiCTFRacer::ReleaseFlag(void)
 		0x554630	public: void aiCTFRacer::PickupFlag(void)
 		0x554640	private: void aiCTFRacer::PreAquireFlag(void)
 		0x5547E0	private: void aiCTFRacer::AquireFlag(void)
 		0x554990	private: void aiCTFRacer::PreDeliverFlag(void)
 		0x554B00	private: void aiCTFRacer::DeliverFlag(void)
 		0x554C00	public: void aiCTFRacer::DrawRouteThroughTraffic(void)
 		0x554C10	public: virtual void * aiCTFRacer::`scalar deleting destructor'(unsigned int)
 		0x554C40	public: aiRaceData::aiRaceData(char *,char *,struct dgStatePack const *)
 		0x555830	public: virtual aiRaceData::~aiRaceData(void)
 		0x5558D0	public: void aiRaceData::SaveData(void)
 		0x555BA0	public: virtual void * aiRaceData::`scalar deleting destructor'(unsigned int)
 		0x555BD0	public: aiCityData::aiCityData(char *,char *)
 		0x5560E0	public: virtual aiCityData::~aiCityData(void)
 		0x5561B0	public: virtual void * aiCityData::`scalar deleting destructor'(unsigned int)
 		0x5561E0	public: aiVehicle::aiVehicle(void)
 		0x5561F0	public: aiVehicle::~aiVehicle(void)
 		0x556200	public: void aiVehicle::Init(int)
 		0x556210	public: virtual void aiVehicle::Reset(void)
 		0x556230	public: virtual void aiVehicle::Update(void)
 		0x556250	public: virtual void aiVehicle::PreAvoid(class Vector3 const &,class Vector3 const &,float,class Vector3 &,class Vector3 &)
 		0x556850	public: virtual float aiVehicle::IsBlockingTarget(class Vector3 const &,class Vector3 const &,float,float)
 		0x556D00	public: virtual void aiVehicle::ReplayDebug(void)
 		0x556D30	j_nullsub_247
 		0x556D40	nullsub_247
 		0x556D50	public: aiRailSet::aiRailSet(void)
 		0x556E10	public: aiRailSet::~aiRailSet(void)
 		0x556E20	public: void aiRailSet::Reset(void)
 		0x556E60	public: void aiRailSet::CalcRailPosition(class Vector3 &,float)
 		0x5577A0	public: void aiRailSet::CalcRailPosOrient(class Vector3 &,class Vector3 &,float)
 		0x558270	public: int aiRailSet::SolveTurnType(class aiPath *,class aiPath *)
 		0x5583F0	public: void aiRailSet::CalcXZPosition(class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &,float)
 		0x5585E0	public: void aiRailSet::CalcXZDirection(class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &,float)
 		0x558780	public: void aiRailSet::CalcXZPosOrient(class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &,float)
 		0x558990	public: void aiRailSet::ComputeXZCurve(class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &)
 		0x558B40	public: void aiRailSet::ComputeXZCurve(class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &,class Vector4 &,class Vector4 &)
 		0x558D00	public: void aiRailSet::SolveXZCurve(class Vector3 &,class Vector3 &,float)
 		0x558D80	public: void aiRailSet::SolveXZPosition(class Vector3 &,float)
 		0x558DC0	public: void aiRailSet::Dump(void)
 		0x558FB0	public: void aiRailSet::ReplayDebug(void)
 		0x5592A0	public: aiVehiclePhysics::aiVehiclePhysics(void)
 		0x559340	public: aiRouteNode::aiRouteNode(void)
 		0x559350	public: void aiRouteNode::Reset(void)
 		0x559380	public: aiVehiclePhysics::~aiVehiclePhysics(void)
 		0x5593E0	public: void aiVehiclePhysics::Init(int,char *,short,int)
 		0x5597A0	public: virtual void aiVehiclePhysics::Reset(void)
 		0x5598A0	public: void aiVehiclePhysics::RegisterRoute(short *,short,class Vector3 const &,class Vector3 const &,int,float,float,bool,bool,bool,bool,bool,bool,float,float,float,float)
 		0x55A570	public: void aiVehiclePhysics::Mirror(class vehCar *)
 		0x55A740	private: void aiVehiclePhysics::DestMapComponent(class Vector3 const &,short *,short *)
 		0x55A8E0	private: void aiVehiclePhysics::CheckForShortcut(void)
 		0x55A8F0	public: void aiVehiclePhysics::DriveRoute(int)
 		0x55AAD0	public: virtual int aiVehiclePhysics::CurrentRoadIdx(class aiPath * *,bool * const,int *)
 		0x55AB50	private: void aiVehiclePhysics::InitShortcut(void)
 		0x55ABE0	private: void aiVehiclePhysics::Shortcut(void)
 		0x55ADA0	private: void aiVehiclePhysics::Stop(void)
 		0x55AE80	private: void aiVehiclePhysics::InitForward(void)
 		0x55AF50	private: void aiVehiclePhysics::Forward(void)
 		0x55B400	private: void aiVehiclePhysics::InitBackup(void)
 		0x55B460	private: void aiVehiclePhysics::Backup(void)
 		0x55B5B0	private: void aiVehiclePhysics::FinishedBackingUp(void)
 		0x55B660	private: void aiVehiclePhysics::CalcSpeed(void)
 		0x55B830	private: void aiVehiclePhysics::CalcRoadSpeed(void)
 		0x55C080	private: float aiVehiclePhysics::CheckDistance(int)
 		0x55C0A0	private: void aiVehiclePhysics::SolveRoadTargetPoint(void)
 		0x55C180	private: void aiVehiclePhysics::SolveShortcutTargetPoint(void)
 		0x55C510	private: int aiVehiclePhysics::PlanRoute(void)
 		0x55C7A0	public: void aiVehiclePhysics::StopRoadTraffic(bool)
 		0x55C860	private: int aiVehiclePhysics::LocateWayPtFromInt(int)
 		0x55CD40	private: int aiVehiclePhysics::LocateWayPtFromRoad(class aiPath *)
 		0x55D9F0	private: void aiVehiclePhysics::CalcRoute(void)
 		0x55DBC0	private: void aiVehiclePhysics::DetermineBestRoute(void)
 		0x55DD10	private: void aiVehiclePhysics::EnumRoutes(int)
 		0x55E0C0	private: int aiVehiclePhysics::CalcObstacleAvoidPoints(class aiObstacle *,int,int,class Vector3 *,class aiObstacle * *,short *,short *)
 		0x55E4D0	private: void aiVehiclePhysics::EnumTargets(class Vector3 &,class aiObstacle *,int,int,int,int,int,int,class Vector3 *,class aiObstacle * *,short *,short *,int *)
 		0x55EC50	private: int aiVehiclePhysics::CalcSharpTurnTarget(int &,int,class Vector3 &)
 		0x55F800	private: void aiVehiclePhysics::SaveTurnTarget(int,int)
 		0x55F9B0	private: void aiVehiclePhysics::InitRoadTurns(void)
 		0x55FB60	private: void aiVehiclePhysics::CalcRoadTurns(void)
 		0x5600B0	private: float aiVehiclePhysics::CalcTurnIntersection(int)
 		0x560900	private: float aiVehiclePhysics::CalcCurrentMaxWidthAdjustment(int)
 		0x560B50	private: float aiVehiclePhysics::CalcCurrentRdOffset(int)
 		0x560DC0	private: float aiVehiclePhysics::CalcNextMaxWidthAdjustment(int)
 		0x561020	private: float aiVehiclePhysics::CalcNextRdOffset(int)
 		0x561290	private: int aiVehiclePhysics::InSharpTurn(int)
 		0x5616F0	private: void aiVehiclePhysics::SaveTarget(int,class Vector3 &,class aiObstacle *,short &,int,short &)
 		0x561950	private: void aiVehiclePhysics::ContinueCheck(int)
 		0x561AD0	private: void aiVehiclePhysics::CalcDestinationTarget(int,class Vector3 &)
 		0x5638D0	private: void aiVehiclePhysics::SetTargetPtToDestination(int)
 		0x563B60	private: void aiVehiclePhysics::CalcRoadTarget(int,class Vector3 &)
 		0x567230	private: class aiObstacle * aiVehiclePhysics::IsTargetBlocked(class Vector3 &,class Vector3 &,int,int,int,int,float,int *)
 		0x5677C0	public: virtual void aiVehiclePhysics::DrawId(void)
 		0x5677D0	public: void aiVehiclePhysics::DrawRouteThroughTraffic(void)
 		0x5677E0	public: void aiVehiclePhysics::DrawTurn(int)
 		0x5677F0	public: void aiVehiclePhysics::Dump(void)
 		0x567920	public: void aiRouteNode::ReplayDebug(void)
 		0x5679D0	public: virtual void aiVehiclePhysics::ReplayDebug(void)
 		0x567B80	public: virtual aiStuck::~aiStuck(void)
 		0x567B90	public: virtual int aiVehiclePhysics::Type(void)
 		0x567BA0	public: virtual int aiVehiclePhysics::CurrentLane(void)
 		0x567BB0	public: virtual int aiVehiclePhysics::CurrentRdVert(void)
 		0x567BC0	public: virtual float aiVehiclePhysics::FrontBumperDistance(void)
 		0x567BD0	public: virtual float aiVehiclePhysics::BackBumperDistance(void)
 		0x567BE0	public: virtual float aiVehiclePhysics::LSideDistance(void)
 		0x567BF0	public: virtual float aiVehiclePhysics::RSideDistance(void)
 		0x567C00	public: virtual float aiVehiclePhysics::Speed(void)
 		0x567C10	public: virtual void aiVehiclePhysics::Position(class Vector3 &)
 		0x567C40	public: virtual class Matrix34 & aiVehiclePhysics::GetMatrix(void)
 		0x567C50	public: virtual int aiVehiclePhysics::CurrentRoadId(void)
 		0x567DF0	public: aiVehicleSpline::aiVehicleSpline(void)
 		0x567EB0	public: aiVehicleSpline::~aiVehicleSpline(void)
 		0x567F30	public: void aiVehicleSpline::Init(char *,int)
 		0x568050	public: virtual void aiVehicleSpline::Reset(void)
 		0x568100	public: virtual void aiVehicleSpline::Update(void)
 		0x568180	public: void aiVehicleSpline::ResetReactTicks(void)
 		0x5681C0	public: virtual int aiVehicleSpline::CurrentRoadIdx(class aiPath * *,bool * const,int *)
 		0x5683F0	public: virtual int aiVehicleSpline::CurrentRdVert(void)
 		0x568410	public: void aiVehicleSpline::UpdateObstacleMap(void)
 		0x5696B0	public: int aiVehicleSpline::DetectPlayerForwardCollision(int)
 		0x5697B0	public: int aiVehicleSpline::DetectPlayerTargetPtCollision(int)
 		0x569930	public: int aiVehicleSpline::DetectPlayerCollision(int)
 		0x569AC0	public: int aiVehicleSpline::DetectPlayerZoneCollision(int)
 		0x569CB0	public: int aiVehicleSpline::IsThePlayerInFrontOfMe(int)
 		0x569DD0	public: int aiVehicleSpline::IsAmbientBlockingPlayer(int)
 		0x569EC0	public: void aiVehicleSpline::AvoidPlayerCollision(int)
 		0x569F70	public: virtual int aiVehicleSpline::InAccident(void)
 		0x569F80	public: int aiVehicleSpline::WaitTime(void)
 		0x569FA0	public: float aiVehicleSpline::TotLength(void)
 		0x569FB0	public: virtual void aiVehicleSpline::Impact(int)
 		0x569FC0	public: float aiVehicleSpline::DistanceToVehicle(class aiVehicleSpline *)
 		0x56A2C0	public: float aiVehicleSpline::DistanceToIntersection(void)
 		0x56A360	public: void aiVehicleSpline::Dump(void)
 		0x56A4F0	public: virtual void aiVehicleSpline::DrawId(void)
 		0x56A500	public: virtual void aiVehicleSpline::ReplayDebug(void)
 		0x56A700	public: virtual int aiVehicleSpline::Type(void)
 		0x56A710	public: aiBanger::aiBanger(class lvlInstance *,int,int)
 		0x56A740	public: aiBanger::~aiBanger(void)
 		0x56A750	public: float aiBanger::Radius(void)
 		0x56A780	public: virtual float aiBanger::BreakThreshold(void)
 		0x56A790	public: virtual int aiBanger::Drivable(void)
 		0x56A7B0	public: virtual void aiBanger::Position(class Vector3 &)
 		0x56A880	public: virtual int aiBanger::CurrentRoadIdx(class aiPath * *,bool * const,int *)
 		0x56A9D0	public: virtual int aiBanger::CurrentRdVert(void)
 		0x56AA30	public: virtual void aiBanger::PreAvoid(class Vector3 const &,class Vector3 const &,float,class Vector3 &,class Vector3 &)
 		0x56AB60	public: virtual float aiBanger::IsBlockingTarget(class Vector3 const &,class Vector3 const &,float,float)
 		0x56ACE0	public: void aiBanger::Draw(void)
 		0x56ACF0	public: virtual float aiBanger::Speed(void)
 		0x56AD00	public: aiGoalAvoidPlayer::aiGoalAvoidPlayer(class aiRailSet *,class aiVehicleAmbient *)
 		0x56AD30	public: aiGoalAvoidPlayer::~aiGoalAvoidPlayer(void)
 		0x56AD40	public: virtual void aiGoalAvoidPlayer::Init(void)
 		0x56AD50	public: virtual void aiGoalAvoidPlayer::Reset(void)
 		0x56AF50	public: virtual void aiGoalAvoidPlayer::Update(void)
 		0x56B200	private: void aiGoalAvoidPlayer::AvoidPlayer(void)
 		0x56B4F0	public: int aiGoalAvoidPlayer::Context(void)
 		0x56B510	public: int aiGoalAvoidPlayer::Priority(void)
 		0x56B520	public: void aiGoalAvoidPlayer::Dump(void)
 		0x56B570	public: void aiGoalAvoidPlayer::ReplayDebug(void)
 		0x56B6D0	public: virtual void aiGoal::Update(void)
 		0x56B6E0	public: aiGoalRegainRail::aiGoalRegainRail(class aiRailSet *,class aiVehicleAmbient *)
 		0x56B710	public: aiGoalRegainRail::~aiGoalRegainRail(void)
 		0x56B720	public: virtual void aiGoalRegainRail::Init(void)
 		0x56B750	public: virtual void aiGoalRegainRail::Reset(void)
 		0x56BD80	public: virtual void aiGoalRegainRail::Update(void)
 		0x56BF00	public: void aiGoalRegainRail::Dump(void)
 		0x56BF60	public: void aiGoalRegainRail::ReplayDebug(void)
 		0x56C0C0	public: aiGoalRandomDrive::aiGoalRandomDrive(class aiRailSet *,class aiVehicleSpline *)
 		0x56C180	public: aiGoalRandomDrive::~aiGoalRandomDrive(void)
 		0x56C190	public: virtual void aiGoalRandomDrive::Init(void)
 		0x56C1B0	public: virtual void aiGoalRandomDrive::Reset(void)
 		0x56CBF0	public: virtual void aiGoalRandomDrive::Update(void)
 		0x56CDC0	public: int aiGoalRandomDrive::Context(void)
 		0x56CDE0	public: int aiGoalRandomDrive::Priority(void)
 		0x56CDF0	private: void aiGoalRandomDrive::SolveVelocity(void)
 		0x56D5F0	private: int aiGoalRandomDrive::UpcomingAccident(void)
 		0x56D6A0	private: float aiGoalRandomDrive::SpeedLimit(void)
 		0x56D6F0	private: int aiGoalRandomDrive::OkayToEnterIntersection(float)
 		0x56D8A0	private: int aiGoalRandomDrive::AnyVehiclesComingThisWay(void)
 		0x56DB20	private: void aiGoalRandomDrive::AvoidCollision(class aiVehicleSpline *,float)
 		0x56DD60	public: void aiGoalRandomDrive::SolvePosition(class Vector3 &,float)
 		0x56DDB0	private: bool aiGoalRandomDrive::SolveRailType(void)
 		0x56ED50	private: void aiGoalRandomDrive::SolveLane(void)
 		0x56EE60	private: void aiGoalRandomDrive::ChangeLanes(void)
 		0x56F3C0	public: void aiGoalRandomDrive::Dump(void)
 		0x56F3F0	public: void aiGoalRandomDrive::ReplayDebug(void)
 		0x56F550	public: aiGoalCollision::aiGoalCollision(class aiRailSet *,class aiVehicleSpline *)
 		0x56F580	public: aiGoalCollision::~aiGoalCollision(void)
 		0x56F590	public: virtual void aiGoalCollision::Init(void)
 		0x56F5A0	public: virtual void aiGoalCollision::Reset(void)
 		0x56F5B0	public: virtual void aiGoalCollision::Update(void)
 		0x56F620	public: int aiGoalCollision::Context(void)
 		0x56F640	public: int aiGoalCollision::Priority(void)
 		0x56F770	public: aiVehicleData::aiVehicleData(void)
 		0x56F790	public: void aiVehicleData::SetFricElas(void)
 		0x56F7C0	public: virtual void aiVehicleData::FileIO(class datParser &)
 		0x56F910	public: virtual void * aiVehicleData::`scalar deleting destructor'(unsigned int)
 		0x56F940	public: virtual char * aiVehicleData::GetClassName(void)
 		0x56F950	public: virtual char const * aiVehicleData::GetDirName(void)
 		0x56F960	public: aiStuck::aiStuck(void)
 		0x56F9F0	public: void aiStuck::Init(class vehCar *)
 		0x56FA10	public: void aiStuck::Impact(void)
 		0x56FA20	public: virtual void aiStuck::Reset(void)
 		0x56FA30	public: int aiStuck::Pegged(void)
 		0x56FAA0	public: virtual void aiStuck::Update(void)
 		0x56FC60	public: virtual void * aiStuck::`scalar deleting destructor'(unsigned int)
 		0x56FCD0	public: asNetwork::asNetwork(void)
 		0x56FD70	public: asNetwork::~asNetwork(void)
 		0x56FDC0	public: int asNetwork::Initialize(int,int,int)
 		0x56FE20	public: int asNetwork::InitializeLobby(int,int)
 		0x56FE90	public: void asNetwork::WaitForLobbyConnection(int)
 		0x56FEF0	public: int asNetwork::JoinLobbySession(void)
 		0x5700E0	public: void asNetwork::SendLobbyProperty(void *,int)
 		0x5701C0	public: void asNetwork::Logout(void)
 		0x5702C0	public: void asNetwork::Deallocate(void)
 		0x570300	public: int asNetwork::CreateInterface(void)
 		0x570320	public: int asNetwork::GetNetworkCaps(void)
 		0x5703D0	public: void asNetwork::GetProtocols(void)
 		0x570400	public: int asNetwork::SetProtocol(int,struct NETCOMMPACK *)
 		0x570760	public: int asNetwork::SetProtocol(int)
 		0x570870	public: void asNetwork::Disconnect(void)
 		0x5708C0	public: char * asNetwork::GetEnumProtocol(int)
 		0x5708F0	public: int asNetwork::GetNumProtocols(void)
 		0x570900	public: int asNetwork::CreatePlayer(char *,void *,int)
 		0x5709C0	public: void asNetwork::DestroyPlayer(void)
 		0x570A00	public: void asNetwork::BootPlayer(int)
 		0x570A30	public: int asNetwork::GetPlayers(struct _GUID *)
 		0x570A60	public: char * asNetwork::GetEnumPlayer(int)
 		0x570A90	public: unsigned long asNetwork::GetPlayerID(int)
 		0x570AD0	public: int asNetwork::GetNumPlayers(void)
 		0x570B90	public: char * asNetwork::GetPlayerName(unsigned long)
 		0x570C60	public: int asNetwork::GetPlayerName(unsigned long,char *)
 		0x570D70	public: void asNetwork::SetPlayerData(unsigned long,void *,int)
 		0x570E10	public: int asNetwork::GetEnumPlayerData(int,void *,int)
 		0x570EE0	public: int asNetwork::GetPlayerData(unsigned long,void *,int)
 		0x570F90	public: unsigned long asNetwork::Ping(unsigned long)
 		0x571070	public: int asNetwork::CreateSession(char *,char *,int,struct NETSESSION_DESC *)
 		0x571170	public: int asNetwork::JoinSession(char *,struct _GUID *,char *)
 		0x571550	public: void asNetwork::CloseSession(void)
 		0x571590	public: char * asNetwork::GetEnumSession(int)
 		0x5715C0	public: int asNetwork::GetEnumSessionID(int)
 		0x5715F0	public: int asNetwork::GetNumSessions(void)
 		0x571600	public: void asNetwork::SealSession(void)
 		0x571700	public: void asNetwork::UnSealSession(void)
 		0x571800	public: void asNetwork::GetSessionData(struct NETSESSION_DESC *)
 		0x5718E0	public: void asNetwork::SetSessionData(struct NETSESSION_DESC *,char *)
 		0x571A00	public: int asNetwork::GetSessionsSynch(int)
 		0x571AB0	public: void asNetwork::GetSessionsAsynch(void)
 		0x571B10	public: void asNetwork::StopSessionsAsynch(void)
 		0x571B90	public: int asNetwork::PollLobby(void)
 		0x571C30	public: int asNetwork::Update(void)
 		0x571D50	public: void asNetwork::HandleAppMessage(struct NET_TXHEAD *,unsigned long,unsigned long)
 		0x571D90	public: void asNetwork::HandleSysMessage(struct DPMSG_GENERIC *)
 		0x572090	public: void asNetwork::GetMessageQueue(unsigned long,unsigned long,unsigned int &,unsigned int &,int)
 		0x5720E0	public: void asNetwork::DumpRxQueueInfo(void)
 		0x572100	public: void asNetwork::DumpTxQueueInfo(void)
 		0x572120	public: void asNetwork::ChatMessage(unsigned long,char *)
 		0x572200	public: int asNetwork::Send(unsigned long,int,void *,unsigned long,int)
 		0x5723F0	public: int asNetwork::GetMyLogicalIndex(void)
 		0x572430	public: int asNetwork::GetGameVersion(int)
 		0x572460	public: int asNetwork::GetEnumSessionStatus(int)
 		0x572490	public: int asNetwork::GetEnumSessionLock(int)
 		0x5724C0	public: void asNetwork::SetEnumSessionLock(int,int)
 		0x5724E0	public: void asNetwork::SetTime(float)
 		0x572500	public: float asNetwork::GetTime(void)
 		0x572540	public: float asNetwork::GetTicks(void)
 		0x572580	int __stdcall EnumSessionCallback(struct DPSESSIONDESC2 const *,unsigned long *,unsigned long,void *)
 		0x572640	int __stdcall EnumConnectionsCallback(struct _GUID const *,void *,unsigned long,struct DPNAME const *,unsigned long,void *)
 		0x5726D0	int __stdcall EnumPlayersCallback(unsigned long,unsigned long,struct DPNAME const *,unsigned long,void *)
 		0x572730	public: int asNetwork::JoinSession(int,char *)
 		0x5727B0	public: int asNetwork::GetNumModems(void)
 		0x5727C0	public: char * asNetwork::GetEnumModem(int)
 		0x5727F0	public: int asNetwork::QueryModems(void)
 		0x572920	int __stdcall EnumModemAddress(struct _GUID const &,unsigned long,void const *,void *)
 		0x572990	public: netScoreInfo::netScoreInfo(void)
 		0x5729B0	public: netZoneScore::netZoneScore(void)
 		0x5729C0	public: netZoneScore::~netZoneScore(void)
 		0x5729D0	public: bool netZoneScore::Init(struct _GUID,struct IDirectPlayLobby3 *)
 		0x572A30	public: void netZoneScore::SendGameSettings(char *)
 		0x572AA0	public: void netZoneScore::SendGameStart(void)
 		0x572AD0	public: void netZoneScore::SendGameStartStaging(void)
 		0x572B00	public: void netZoneScore::SendGameEnd(void)
 		0x572B50	public: void netZoneScore::InitResults(int,bool)
 		0x572BE0	public: asNetObject::asNetObject(void)
 		0x572C00	public: virtual asNetObject::~asNetObject(void)
 		0x572C10	public: virtual void asNetObject::Update(void)
 		0x572C20	public: virtual void * asNetObject::`scalar deleting destructor'(unsigned int)
 		0x572C50	void zipAutoInit(void)
 		0x572D20	void zipMultiAutoInit(char const *)
 		0x572F80	public: int zipHandle::Read(void *,int)
 		0x573080	public: int zipHandle::Seek(int,enum seekWhence)
 		0x5731A0	public: static int zipFile::zipOpen(char const *,bool)
 		0x5731F0	public: static int zipFile::zipCreate(char const *)
 		0x573210	public: static int zipFile::zipRead(int,void *,int)
 		0x573230	public: static int zipFile::zipWrite(int,void const *,int)
 		0x573250	public: static int zipFile::zipSeek(int,int,enum seekWhence)
 		0x573270	public: static int zipFile::zipClose(int)
 		0x5732A0	public: static int zipFile::zipEnumFiles(char const *,void (__cdecl*)(char const *,bool,void *),void *)
 		0x5732E0	public: static int zipFile::zipSize(int)
 		0x573300	public: zipFile::zipFile(void)
 		0x573320	public: zipFile::~zipFile(void)
 		0x573360	public: static void zipFile::KillAll(void)
 		0x573390	private: int zipFile::internalSeek(int)
 		0x573410	private: int zipFile::internalRead(void *,int,bool)
 		0x573480	public: bool zipFile::Init(char const *)
 		0x573A80	public: int zipFile::Open(char const *)
 		0x573B60	public: int zipFile::EnumFiles(char const *,void (__cdecl*)(char const *,bool,void *),void *)
 		0x573C60	_inflateReset
 		0x573CB0	_inflateEnd
 		0x573D00	_inflateInit2_
 		0x573E20	_inflateInit_
 		0x573E40	_inflate
 		0x574270	_inflateSetDictionary
 		0x574300	_inflateSync
 		0x5743E0	_inflateSyncPoint
 		0x574410	_adler32
 		0x574550	_zlibVersion
 		0x574560	_zError
 		0x574580	void * zcalloc(void *,unsigned int,unsigned int)
 		0x5745A0	void zcfree(void *,void *)
 		0x5745C0	void inflate_blocks_reset(struct inflate_blocks_state *,struct z_stream_s *,unsigned long *)
 		0x574640	struct inflate_blocks_state * inflate_blocks_new(struct z_stream_s *,unsigned long (__cdecl*)(unsigned long,unsigned char const *,unsigned int),unsigned int)
 		0x5746F0	int inflate_blocks(struct inflate_blocks_state *,struct z_stream_s *,int)
 		0x575340	int inflate_blocks_free(struct inflate_blocks_state *,struct z_stream_s *)
 		0x575380	void inflate_set_dictionary(struct inflate_blocks_state *,unsigned char const *,unsigned int)
 		0x5753C0	int inflate_blocks_sync_point(struct inflate_blocks_state *)
 		0x5753D0	struct inflate_codes_state * inflate_codes_new(unsigned int,unsigned int,struct inflate_huft_s *,struct inflate_huft_s *,struct z_stream_s *)
 		0x575410	int inflate_codes(struct inflate_blocks_state *,struct z_stream_s *,int)
 		0x575B30	void inflate_codes_free(struct inflate_codes_state *,struct z_stream_s *)
 		0x575B50	int inflate_trees_bits(unsigned int *,unsigned int *,struct inflate_huft_s * *,struct inflate_huft_s *,struct z_stream_s *)
 		0x576020	int inflate_trees_dynamic(unsigned int,unsigned int,unsigned int *,unsigned int *,unsigned int *,struct inflate_huft_s * *,struct inflate_huft_s * *,struct inflate_huft_s *,struct z_stream_s *)
 		0x5761B0	int inflate_trees_fixed(unsigned int *,unsigned int *,struct inflate_huft_s * *,struct inflate_huft_s * *,struct z_stream_s *)
 		0x5761E0	int inflate_flush(struct inflate_blocks_state *,struct z_stream_s *,int)
 		0x576320	int inflate_fast(unsigned int,unsigned int,struct inflate_huft_s *,struct inflate_huft_s *,struct inflate_blocks_state *,struct z_stream_s *)
 		0x5766A0	public: static void memMemoryAllocator::LogAllocations(int)
 		0x5766B0	public: static class memMemoryAllocator * memMemoryAllocator::FindHeap(void *)
 		0x5766F0	public: memMemoryAllocator::memMemoryAllocator(void)
 		0x576720	public: memMemoryAllocator::~memMemoryAllocator(void)
 		0x576730	public: void memMemoryAllocator::Init(void *,unsigned int,bool,bool)
 		0x576790	public: void memMemoryAllocator::Kill(void)
 		0x5767A0	public: void * memMemoryAllocator::Allocate(unsigned int,bool)
 		0x576A20	public: void memMemoryAllocator::CheckPointer(void *)
 		0x576A80	public: void memMemoryAllocator::Free(void *,bool)
 		0x576BD0	private: void memMemoryAllocator::Unlink(struct memMemoryAllocator::node *)
 		0x576C30	private: void memMemoryAllocator::Link(struct memMemoryAllocator::node *)
 		0x576C80	public: void * memMemoryAllocator::Reallocate(void *,unsigned int)
 		0x576CE0	private: void memMemoryAllocator::VerifyBlock(void *)
 		0x576D10	public: void memMemoryAllocator::GetStats(struct memMemStats *,bool)
 		0x576DB0	public: void memMemoryAllocator::SanityCheck(void)
 		0x576F20	int HeapAssert(void *,int,char *,int)
 		0x577020	public: bool memMemoryAllocator::CopyHeap(class memMemoryAllocator *)
 		0x577070	public: unsigned int memMemoryAllocator::CompareHeap(class memMemoryAllocator *)
 		0x577170	public: static void memMemoryAllocator::DisplayUsed(char const *)
 		0x5771D8	get_heapsize
 		0x5771E0	public: memSafeHeap::memSafeHeap(void)
 		0x5771F1	get_checkalloc
 		0x577200	public: memSafeHeap::~memSafeHeap(void)
 		0x577210	public: void memSafeHeap::Init(class memMemoryAllocator *,unsigned int,bool,bool,bool)
 		0x577280	public: void memSafeHeap::Restart(void)
 		0x5772B0	public: void memSafeHeap::Kill(void)
 		0x5772E0	protected: void memSafeHeap::Activate(void)
 		0x577330	protected: void memSafeHeap::Deactivate(void)
 		0x577360	void * operator new(unsigned int)
 		0x577380	void operator delete(void *)
 		0x5773A0	void * operator new[](unsigned int)
 		0x5773C0	void operator delete[](void *)
 		0x577410	public: gizBridge::gizBridge(void)
 		0x577490	public: gizBridge::~gizBridge(void)
 		0x5774F0	public: virtual void gizBridge::Reset(void)
 		0x577530	public: void gizBridge::Init(char *,class Matrix34 const &)
 		0x577620	private: void gizBridge::Reposition(void)
 		0x5776D0	public: void gizBridge::Update(void)
 		0x577910	public: bool gizBridge::Trigger(void)
 		0x577940	public: void gizBridge::Cull(int)
 		0x577950	public: gizBridgeMgr::gizBridgeMgr(void)
 		0x5779B0	public: virtual gizBridgeMgr::~gizBridgeMgr(void)
 		0x577A40	public: virtual void gizBridgeMgr::Reset(void)
 		0x577A70	public: bool gizBridgeMgr::Init(char *,char *,char *)
 		0x577F90	public: virtual void gizBridgeMgr::Update(void)
 		0x577FF0	public: virtual void gizBridgeMgr::Cull(void)
 		0x5780E0	private: bool gizBridgeMgr::CheckProximity(class gizBridge *)
 		0x578160	public: class gizBridge * gizBridgeMgr::GetBridges(int)
 		0x578180	public: void gizBridgeMgr::AddProximityTrigger(class Vector3 *)
 		0x5781A0	j_??1lvlInstance@@QAE@XZ_2
 		0x5781B0	public: virtual void * gizBridgeMgr::`scalar deleting destructor'(unsigned int)
 		0x5781E0	public: void * gizBridge::`vector deleting destructor'(unsigned int)
 		0x578240	public: virtual void gizBridge::Draw(int)
 		0x578250	public: virtual unsigned int gizBridge::SizeOf(void)
 		0x578260	public: gizSailboat::gizSailboat(void)
 		0x5782B0	public: gizSailboat::~gizSailboat(void)
 		0x578320	public: virtual void gizSailboat::Reset(void)
 		0x578330	public: void gizSailboat::Init(char *,class dgPath *)
 		0x578410	public: void gizSailboat::Update(void)
 		0x578490	public: void gizSailboat::SetSpeed(float)
 		0x5784B0	public: gizSailboatMgr::gizSailboatMgr(void)
 		0x578520	public: virtual gizSailboatMgr::~gizSailboatMgr(void)
 		0x5785C0	public: virtual void gizSailboatMgr::Reset(void)
 		0x5785F0	public: bool gizSailboatMgr::Init(char *,char *,char *)
 		0x578770	public: virtual void gizSailboatMgr::Update(void)
 		0x5787A0	private: void gizSailboatMgr::ApplyTuning(void)
 		0x578800	public: virtual void * gizSailboatMgr::`scalar deleting destructor'(unsigned int)
 		0x578830	public: void * gizSailboat::`vector deleting destructor'(unsigned int)
 		0x578890	public: virtual unsigned int gizSailboat::SizeOf(void)
 		0x5788A0	public: gizTrainCar::gizTrainCar(void)
 		0x5788C0	public: gizTrainCar::~gizTrainCar(void)
 		0x578930	public: void gizTrainCar::Reset(int)
 		0x578970	public: void gizTrainCar::Init(char *,class dgPath *,float)
 		0x578A30	public: void gizTrainCar::Update(float)
 		0x578B20	public: bool gizTrainCar::IsFirstStop(void)
 		0x578B30	public: bool gizTrainCar::IsLastStop(void)
 		0x578B50	public: gizTrain::gizTrain(void)
 		0x578BC0	public: gizTrain::~gizTrain(void)
 		0x578C20	public: void gizTrain::Reset(void)
 		0x578C60	public: void gizTrain::Init(char *,class dgPath *)
 		0x578CC0	public: void gizTrain::CalcTrainAccel(void)
 		0x578CD0	public: void gizTrain::Update(void)
 		0x578EF0	public: bool gizTrain::InStation(void)
 		0x578F10	public: gizTrainMgr::gizTrainMgr(void)
 		0x578F60	public: virtual gizTrainMgr::~gizTrainMgr(void)
 		0x578FF0	public: virtual void gizTrainMgr::Reset(void)
 		0x579020	public: bool gizTrainMgr::Init(char *,char *,char *)
 		0x579170	public: virtual void gizTrainMgr::Update(void)
 		0x5791B0	private: void gizTrainMgr::ApplyTuning(void)
 		0x5791C0	public: virtual void * gizTrainMgr::`scalar deleting destructor'(unsigned int)
 		0x5791F0	public: void * gizTrain::`vector deleting destructor'(unsigned int)
 		0x579250	public: virtual unsigned int gizTrainCar::SizeOf(void)
 		0x579260	public: gizFerry::gizFerry(void)
 		0x5792D0	public: gizFerry::~gizFerry(void)
 		0x579350	public: virtual void gizFerry::Reset(void)
 		0x5793A0	public: void gizFerry::Init(char *,class dgPath *)
 		0x579460	public: void gizFerry::Update(void)
 		0x579520	public: void gizFerry::SetSpeed(float)
 		0x579540	public: void gizFerry::Cull(int)
 		0x579550	public: gizFerryMgr::gizFerryMgr(void)
 		0x5795C0	public: virtual gizFerryMgr::~gizFerryMgr(void)
 		0x579650	public: virtual void gizFerryMgr::Reset(void)
 		0x579680	public: bool gizFerryMgr::Init(char *,char *,char *)
 		0x5797D0	public: virtual void gizFerryMgr::Update(void)
 		0x579820	public: virtual void gizFerryMgr::Cull(void)
 		0x579910	private: void gizFerryMgr::ApplyTuning(void)
 		0x579970	public: virtual void * gizFerryMgr::`scalar deleting destructor'(unsigned int)
 		0x5799A0	public: void * gizFerry::`vector deleting destructor'(unsigned int)
 		0x579A00	public: virtual void gizFerry::Draw(int)
 		0x579A10	public: virtual unsigned int gizFerry::SizeOf(void)
 		0x579A20	public: gizParkedCarMgr::gizParkedCarMgr(void)
 		0x579A80	public: virtual gizParkedCarMgr::~gizParkedCarMgr(void)
 		0x579AE0	public: virtual void gizParkedCarMgr::Reset(void)
 		0x579AF0	public: bool gizParkedCarMgr::Init(char *,char *,char *)
 		0x579BD0	gizParkedCarMgr_EnumeratePath
 		0x579CB0	public: virtual void gizParkedCarMgr::Update(void)
 		0x579CC0	private: void gizParkedCarMgr::ApplyTuning(void)
 		0x579CD0	public: virtual void * gizParkedCarMgr::`scalar deleting destructor'(unsigned int)
 		0x579D00	public: mmBridgeAudio::mmBridgeAudio(void)
 		0x579D20	public: virtual mmBridgeAudio::~mmBridgeAudio(void)
 		0x579D30	public: void mmBridgeAudio::Activate(int)
 		0x579D70	public: void mmBridgeAudio::Deactivate(int)
 		0x579DB0	public: gizInstance::gizInstance(void)
 		0x579E10	public: gizInstance::~gizInstance(void)
 		0x579E30	public: virtual class Vector3 const & gizInstance::GetPosition(void)
 		0x579E40	public: virtual class Matrix34 const & gizInstance::GetMatrix(class Matrix34 &)
 		0x579E60	public: virtual void gizInstance::SetMatrix(class Matrix34 const &)
 		0x579E90	public: void gizInstance::Init(char *,int)
 		0x579F30	public: virtual void gizInstance::Draw(int)
 		0x57A050	public: gizPathspline::gizPathspline(void)
 		0x57A080	public: gizPathspline::~gizPathspline(void)
 		0x57A090	public: void gizPathspline::Reset(void)
 		0x57A0E0	public: void gizPathspline::Init(class dgPath *,float)
 		0x57A100	protected: void gizPathspline::Compute(class Vector3 &,class Vector3 &,class Vector3 &,class Vector3 &)
 		0x57A370	protected: void gizPathspline::Solve(class Vector3 &,class Vector3 &,float)
 		0x57A410	public: void gizPathspline::Update(class Vector3 &,class Vector3 &,float)
 		0x57A440	public: void gizPathspline::UpdateRatio(class Vector3 &,class Vector3 &,float)
 		0x57A520	public: float gizPathspline::GetCurrRatio(void)
 		0x57A530	protected: void gizPathspline::ComputePath(int,int,int)
 		0x57A6D0	protected: void gizPathspline::IncrementPath(void)
 		0x57A710	protected: void gizPathspline::DecrementPath(void)
 		0x57A750	public: int gizPathspline::GetNumVertex(void)
 		0x57A760	public: void gizPathspline::SetSpeed(float)
 		0x57A780	public: class Vector3 & gizPathspline::GetVertex(int)
 		0x57A7A0	public: int pedAnimation::LookupSequence(char *)
 		0x57A800	public: void pedAnimation::Load(char *,class Stream *)
 		0x57AB40	public: static void pedAnimation::Init(void)
 		0x57AB60	public: void pedAnimation::DrawSkeleton(int,class crSkeleton *)
 		0x57ADB0	public: void pedAnimationInstance::Init(char *)
 		0x57ADE0	private: class pedAnimation * pedAnimationInstance::Load(char const *)
 		0x57B270	public: void pedAnimationInstance::PreUpdate(float)
 		0x57B2C0	public: void pedAnimationInstance::Reset(void)
 		0x57B2F0	public: void pedAnimationInstance::Update(void)
 		0x57B370	public: void pedAnimationInstance::Draw(bool)
 		0x57B510	public: void pedAnimationInstance::DrawShadow(void)
 		0x57B520	public: void pedAnimationInstance::VerifySeq(int)
 		0x57B550	public: void pedAnimationInstance::Start(int)
 		0x57B580	public: aiPedestrianInstance::aiPedestrianInstance(class aiPedestrian *)
 		0x57B5A0	public: virtual class Matrix34 const & aiPedestrianInstance::GetMatrix(class Matrix34 &)
 		0x57B5B0	public: virtual void aiPedestrianInstance::SetMatrix(class Matrix34 const &)
 		0x57B5C0	public: virtual class Vector3 const & aiPedestrianInstance::GetPosition(void)
 		0x57B5D0	public: virtual int aiPedestrianInstance::ComputeLod(float,float)
 		0x57B5E0	public: virtual unsigned int aiPedestrianInstance::SizeOf(void)
 		0x57B5F0	public: virtual void aiPedestrianInstance::Draw(int)
 		0x57B700	public: virtual void aiPedestrianInstance::DrawShadow(void)
 		0x57B710	public: virtual void aiPedestrianInstance::DrawShadowMap(void)
 		0x57B720	public: virtual class dgPhysEntity * aiPedestrianInstance::GetEntity(void)
 		0x57B730	public: virtual class dgPhysEntity * aiPedestrianInstance::AttachEntity(void)
 		0x57B750	public: virtual class Vector3 const & aiPedestrianInstance::GetVelocity(void)
 		0x57B760	public: virtual void aiPedestrianInstance::Detach(void)
 		0x57B770	public: virtual class phBound const * aiPedestrianInstance::GetBound(int)
 		0x57B780	public: virtual bool aiPedestrianInstance::IsCollidable(void)
 		0x57B8B0	public: pedRagdollMgr::pedRagdollMgr(void)
 		0x57B910	public: virtual pedRagdollMgr::~pedRagdollMgr(void)
 		0x57B9B0	public: void pedRagdollMgr::Init(int,char * *)
 		0x57BAF0	public: class pedActive * pedRagdollMgr::Attach(class aiPedestrianInstance *)
 		0x57BB80	public: void pedRagdollMgr::Detach(class aiPedestrianInstance *)
 		0x57BBB0	public: bool pedRagdollMgr::UnusedActive(void)
 		0x57BBD0	public: virtual void pedRagdollMgr::Reset(void)
 		0x57BC10	public: virtual void pedRagdollMgr::Update(void)
 		0x57BC80	public: virtual void * pedRagdollMgr::`vector deleting destructor'(unsigned int)
 		0x57BCB0	public: void * pedActiveData::`vector deleting destructor'(unsigned int)
 		0x57BD10	public: virtual void * pedActive::`vector deleting destructor'(unsigned int)
 		0x57BD70	public: pedActive::pedActive(void)
 		0x57BE90	public: pedActiveData::pedActiveData(void)
 		0x57BEA0	public: void pedActiveData::Init(char const *)
 		0x57BF80	public: virtual pedActive::~pedActive(void)
 		0x57C040	public: pedActiveData::~pedActiveData(void)
 		0x57C090	public: int pedActive::IsAsleep(void)
 		0x57C0C0	public: virtual void pedActive::Reset(void)
 		0x57C0F0	public: virtual void pedActive::Update(void)
 		0x57C170	public: virtual void pedActive::Activate(class aiPedestrianInstance *,class pedActiveData *)
 		0x57C260	public: virtual void pedActive::Deactivate(void)
 		0x57C290	public: virtual class phInertialCS * pedActive::GetICS(void)
 		0x57C2A0	public: virtual class lvlInstance * pedActive::GetInst(void)
 		0x57C2B0	public: void pedActive::SetRagdollBlend(float)
 		0x57C2C0	public: void pedActive::StartRagdoll(void)
 		0x57C2D0	public: void pedActive::StopRagdoll(void)
 		0x57C2E0	public: virtual void pedActive::FirstImpactCallback(void)
 		0x57C4D0	public: virtual void * pedActive::`scalar deleting destructor'(unsigned int)
 		0x57C500	public: virtual void pedActive::PostUpdate(void)
 		0x57C510	public: crSkeleton::crSkeleton(void)
 		0x57C5C0	public: crSkeleton::~crSkeleton(void)
 		0x57C5D0	public: void crSkeleton::Init(class crSkeletonData const &,class Matrix34 *)
 		0x57C630	public: void crSkeleton::Update(void)
 		0x57C650	public: void crSkeleton::Attach(class Matrix34 * const)const 
 		0x57C690	public: void crSkeleton::Attach(class Matrix44 * const)const 
 		0x57C730	public: crSkeletonData::crSkeletonData(void)
 		0x57C740	public: crSkeletonData::~crSkeletonData(void)
 		0x57C750	public: bool crSkeletonData::Load(char const *)
 		0x57C8C0	public: class crBoneData * crSkeletonData::FindBone(char const *,int,char)const 
 		0x57C9C0	public: int crSkeletonData::HowMany(char const *,char)const 
 		0x57CA00	private: void crSkeletonData::InitMirror(void)
 		0x57CB20	public: crBone::crBone(void)
 		0x57CB50	public: void crBone::Transform(class Matrix34 *)
 		0x57CB90	public: crBoneData::crBoneData(void)
 		0x57CC00	public: void crBoneData::AddChild(class crBoneData *)
 		0x57CC40	public: bool crBoneData::Load(class datTokenizer &,class crBoneData * *,int &)
 		0x57CD50	public: void crBoneData::Transform(class Matrix34 const *,class crBone *)const 
 		0x57CDC0	public: void crBoneData::ApplyLimits(class Matrix34 &)const 
 		0x57CE60	public: crAnimation::crAnimation(int,int)
 		0x57CF20	private: crAnimation::crAnimation(void)
 		0x57CF50	public: virtual crAnimation::~crAnimation(void)
 		0x57D010	private: static void crAnimation::DeleteAnimTable(void)
 		0x57D070	private: static void crAnimation::DeleteChanTable(void)
 		0x57D0D0	public: static bool crAnimation::AnimExists(char const *)
 		0x57D0F0	public: static void crAnimation::OutputAnimationList(void)
 		0x57D150	public: static void crAnimation::InitHashTables(void)
 		0x57D210	public: static class crAnimation * crAnimation::GetAnimation(char const *,bool,bool,class crAnimFrame *,bool)
 		0x57D300	public: static class crAnimation * crAnimation::GetChanAnimation(char const *,bool)
 		0x57D3D0	private: bool crAnimation::LoadAnim(char const *,bool)
 		0x57D590	public: bool crAnimation::SaveAnim(char const *)
 		0x57D670	private: bool crAnimation::LoadChanAnim(char const *)
 		0x57D7B0	public: void crAnimation::Normalize(bool)
 		0x57D810	public: void crAnimation::NormalizeX(void)
 		0x57D860	public: void crAnimation::NormalizeY(void)
 		0x57D8C0	public: void crAnimation::ZeroX(void)
 		0x57D8F0	public: void crAnimation::ZeroY(void)
 		0x57D920	public: void crAnimation::ZeroYSeg(int,int)
 		0x57D960	public: void crAnimation::Subtract(class crAnimFrame &)
 		0x57D9A0	public: void crAnimation::CopyAnim(class crAnimation *,int,int)
 		0x57DA90	public: void crAnimation::Flip(void)
 		0x57DAC0	public: void crAnimation::GetBlendFrame(class crAnimFrame &,float)const 
 		0x57DB60	public: virtual void * crAnimation::`scalar deleting destructor'(unsigned int)
 		0x57DB90	public: void * crAnimFrame::`vector deleting destructor'(unsigned int)
 		0x57DBF0	public: void crAnimFrame::`default constructor closure'(void)
 		0x57DC00	float * sAcquireBuffer(int)
 		0x57DC50	bool sIsBuffer(float *)
 		0x57DC80	public: static void crAnimFrame::AllocateBuffers(int,int)
 		0x57DD00	public: static void crAnimFrame::DeallocateBuffers(void)
 		0x57DDA0	public: crAnimFrame::crAnimFrame(bool)
 		0x57DDE0	public: crAnimFrame::crAnimFrame(class crAnimFrame const &)
 		0x57DE10	public: crAnimFrame::~crAnimFrame(void)
 		0x57DE70	public: class crAnimFrame const & crAnimFrame::operator=(class crAnimFrame const &)
 		0x57DE90	private: void crAnimFrame::Copy(class crAnimFrame const &)
 		0x57DED0	public: void crAnimFrame::Init(int)
 		0x57DF10	public: void crAnimFrame::LoadBin(class Stream *,int)
 		0x57DF40	public: void crAnimFrame::SaveBin(class Stream *)
 		0x57DF60	public: void crAnimFrame::LoadAscii(class datTokenizer &,int)
 		0x57DFA0	public: void crAnimFrame::Print(void)
 		0x57E010	public: void crAnimFrame::Mirror(class crSkeletonData const *)
 		0x57E100	public: void crAnimFrame::Flip(void)
 		0x57E110	public: void crAnimFrame::Blend(float,class crAnimFrame const &,class crAnimFrame const &,int,int)
 		0x57E1B0	public: void crAnimFrame::Add(class crAnimFrame const &,int,int)
 		0x57E200	public: void crAnimFrame::AddScaled(class crAnimFrame const &,float,int,int)
 		0x57E250	public: void crAnimFrame::Merge(class crAnimFrame const &,float)
 		0x57E2E0	public: void crAnimFrame::Zero(void)
 		0x57E300	public: void crAnimFrame::Pose(class crSkeleton &,bool)
 		0x57E3C0	public: crKinematicsBase::crKinematicsBase(void)
 		0x57E3E0	public: virtual crKinematicsBase::~crKinematicsBase(void)
 		0x57E3F0	public: virtual void crKinematicsBase::Init(class crSkeleton &,class crBodyDataBase const &)
 		0x57E410	public: virtual void crKinematicsBase::Reset(void)
 		0x57E420	public: virtual void crKinematicsBase::Update(void)
 		0x57E430	public: virtual void crKinematicsBase::MatchPose(void)
 		0x57E440	public: virtual void crKinematicsBase::SetIKBlend(float)
 		0x57E450	public: virtual void crKinematicsBase::SetLimp(bool)
 		0x57E460	public: crKinematics::crKinematics(void)
 		0x57E590	public: virtual crKinematics::~crKinematics(void)
 		0x57E600	public: virtual void crKinematics::Reset(void)
 		0x57E620	public: virtual void crKinematics::SetIKBlend(float)
 		0x57E680	public: virtual void crKinematics::SetLimp(bool)
 		0x57E6E0	public: virtual void crKinematics::MatchPose(void)
 		0x57E790	public: void crKinematics::TestPose(void)
 		0x57E880	public: virtual void crKinematics::Update(void)
 		0x57E970	public: virtual void * crKinematicsBase::`scalar deleting destructor'(unsigned int)
 		0x57E9A0	public: virtual void * crKinematics::`scalar deleting destructor'(unsigned int)
 		0x57E9D0	public: crBodyDataBase::crBodyDataBase(class crSkeletonData &)
 		0x57E9F0	public: virtual crBodyDataBase::~crBodyDataBase(void)
 		0x57EA00	public: crBodyData::crBodyData(class crSkeletonData &)
 		0x57EB80	public: virtual crBodyData::~crBodyData(void)
 		0x57EC00	public: virtual void * crBodyDataBase::`scalar deleting destructor'(unsigned int)
 		0x57EC30	public: virtual void * crBodyData::`scalar deleting destructor'(unsigned int)
 		0x57EC60	public: crIKGoal::crIKGoal(void)
 		0x57EC90	public: void crIKGoal::ToMatrix(class Matrix34 &)const 
 		0x57ECC0	public: void crIKGoal::FromMatrix(class Matrix34 &)
 		0x57ECF0	public: crLegData::crLegData(void)
 		0x57ED20	public: virtual void crLegData::Init(class crSkeletonData &,char)
 		0x57EE70	public: virtual void crLegData::MatchPose(class crSkeleton &,class crIKGoal &)const 
 		0x57EF00	protected: float crLegData::Acosf(float)const 
 		0x57EF60	public: virtual void crLegData::SolveIK(class crSkeleton &,class crIKGoal &)const 
 		0x57FF20	public: virtual void crLegData::SolveLimpIK(class crSkeleton &,class crIKGoal &)const 
 		0x5804C0	public: crArmData::crArmData(void)
 		0x580500	public: virtual void crArmData::Init(class crSkeletonData &,char)
 		0x580660	public: virtual void crArmData::MatchPose(class crSkeleton &,class crIKGoal &)const 
 		0x5806C0	public: virtual void crArmData::SolveIK(class crSkeleton &,class crIKGoal &)const 
 		0x580CB0	public: crHeadData::crHeadData(void)
 		0x580CD0	public: virtual void crHeadData::Init(class crSkeletonData &)
 		0x580DA0	public: virtual void crHeadData::MatchPose(class crSkeleton &,class crIKGoal &)const 
 		0x580E00	public: virtual void crHeadData::SolveIK(class crSkeleton &,class crIKGoal &)const 
 		0x580FE0	public: crSpineData::crSpineData(void)
 		0x581000	public: virtual void crSpineData::Init(class crSkeletonData &)
 		0x5810F0	public: crSpineData::~crSpineData(void)
 		0x581110	public: virtual void crSpineData::MatchPose(class crSkeleton &,class crIKGoal &)const 
 		0x581170	public: virtual void crSpineData::SolveIK(class crSkeleton &,class crIKGoal &)const 
 		0x581330	___setargv
 		0x5813DA	_parse_cmdline
 		0x5815BF	nullsub_222
 		0x5815C0	__cfltcvt_init
 		0x581608	__ftol
 		0x58162F	_fclose
 		0x581685	__fsopen
 		0x5816A5	_fopen
 		0x5816B8	_atol
 		0x581743	_atoi
 		0x58174E	__atoi64
 		0x581808	_system
 		0x58189E	_remove
 		0x5818C8	__unlink
 		0x5818D3	__access
 		0x581917	__cinit
 		0x581944	_exit
 		0x581955	__exit
 		0x581966	__cexit
 		0x581975	__c_exit
 		0x581984	_doexit
 		0x581A1D	__initterm
 		0x581A37	void __stdcall _JumpToContinuation(void *,struct EHRegistrationNode *)
 		0x581A80	void __stdcall _UnwindNestedFrames(struct EHRegistrationNode *,struct EHExceptionRecord *)
 		0x581AA8	$ReturnPoint$16567
 		0x581ACF	___CxxFrameHandler
 		0x581B05	___CxxLongjmpUnwind@4
 		0x581B1F	void * _CallCatchBlock2(struct EHRegistrationNode *,struct _s_FuncInfo const *,void *,int,unsigned long)
 		0x581B73	enum _EXCEPTION_DISPOSITION CatchGuardHandler(struct EHExceptionRecord *,struct CatchGuardRN *,void *,void *)
 		0x581B98	int _CallSETranslator(struct EHExceptionRecord *,struct EHRegistrationNode *,void *,void *,struct _s_FuncInfo const *,int,struct EHRegistrationNode *)
 		0x581C1E	$ExceptionContinuation$16667
 		0x581C4C	enum _EXCEPTION_DISPOSITION TranslatorGuardHandler(struct EHExceptionRecord *,struct TranslatorGuardRN *,void *,void *)
 		0x581CC1	struct _s_TryBlockMapEntry const * _GetRangeOfTrysToCheck(struct _s_FuncInfo const *,int,int,unsigned int *,unsigned int *)
 		0x581D3C	__global_unwind2
 		0x581D54	_gu_return
 		0x581D5C	__unwind_handler
 		0x581D7D	_uh_return
 		0x581D7E	__local_unwind2
 		0x581D9B	_lu_top
 		0x581DD6	__NLG_Return2
 		0x581DD8	_lu_done
 		0x581DE6	__abnormal_termination
 		0x581E08	_at_done
 		0x581E09	__NLG_Notify1
 		0x581E12	__NLG_Notify
 		0x581E1C	__NLG_Go
 		0x581E25	__NLG_Dispatch
 		0x581E2A	_sprintf
 		0x581E84	___crtCompareStringA_SEH
 		0x581EB7	_lh_top
 		0x581F0B	_lh_continue
 		0x581F16	_lh_dismiss
 		0x581F1D	_lh_bagit
 		0x581F24	_lh_unwinding
 		0x581F39	_lh_return
 		0x581F41	__seh_longjmp_unwind@4
 		0x581F5C	start
 		0x582052	__amsg_exit
 		0x582077	_fast_error_exit
 		0x58209B	void __stdcall `eh vector destructor iterator'(void *,unsigned int,int,void (__thiscall*)(void *))
 		0x58211B	void __stdcall __ArrayUnwind(void *,unsigned int,int,void (__thiscall*)(void *))
 		0x582190	__CIpow
 		0x5821A9	_pow
 		0x5823B0	_strncpy
 		0x5823D4	src_misaligned
 		0x5823F0	tail_loop_start
 		0x5823F5	copy_tail_loop
 		0x582402	fill_tail_end1
 		0x58240A	align_dest
 		0x582412	dest_align_loop
 		0x582424	dest_align_loop_end
 		0x58242B	finish_loop
 		0x58242E	fill_tail_zero_bytes
 		0x582433	finish
 		0x582439	main_loop
 		0x582441	main_loop_entrance
 		0x58248F	fill_with_EOS_dwords
 		0x582497	fill_dwords_with_EOS
 		0x582499	fill_with_EOS_loop
 		0x5824A1	fill_tail
 		0x5824A6	fill_tail_end
 		0x5824B0	_strncmp
 		0x5824CA	okay
 		0x5824DD	firstbig
 		0x5824DF	lastbig
 		0x5824E1	toend
 		0x5824E8	_printf
 		0x582519	__purecall
 		0x582522	void __stdcall `eh vector constructor iterator'(void *,unsigned int,int,void (__thiscall*)(void *),void (__thiscall*)(void *))
 		0x5825A4	_atof
 		0x5825F1	_strtok
 		0x58268D	_localtime
 		0x5827ED	_time
 		0x5828C9	_modf
 		0x5829EA	__onexit
 		0x582A57	_atexit
 		0x582A69	___onexitinit
 		0x582AA0	_strstr
 		0x582AB8	findnext
 		0x582AC9	loop_start
 		0x582ACC	in_loop
 		0x582AD4	not_found
 		0x582ADA	first_char_found
 		0x582AE1	two_first_chars_equal
 		0x582AE4	compare_loop
 		0x582B07	strchr_call
 		0x582B13	match
 		0x582B1A	empty_str2
 		0x582B20	_floor
 		0x582BF0	__alloca_probe
 		0x582BFC	probepages
 		0x582C10	lastpage
 		0x582C1F	_ceil
 		0x582CEE	_sscanf
 		0x582D30	_fmod
 		0x582D3A	__CIfmod
 		0x582D44	fFMOD
 		0x582D46	remloop
 		0x582D53	badP5_fprem
 		0x582D58	fprem_done
 		0x582D70	__CIacos
 		0x582D84	_acos
 		0x582E3B	_fprintf
 		0x582E6D	___initstdio
 		0x582F12	___endstdio
 		0x582F26	_getenv
 		0x582FB0	_strrchr
 		0x582FD7	_isalpha
 		0x583005	_isupper
 		0x58302D	_islower
 		0x583055	_isdigit
 		0x58307D	_isxdigit
 		0x5830AA	_isspace
 		0x5830D2	_ispunct
 		0x5830FA	_isalnum
 		0x583128	_isprint
 		0x583156	_isgraph
 		0x583184	_iscntrl
 		0x5831AC	___isascii
 		0x5831B9	___toascii
 		0x5831C1	___iscsymf
 		0x5831FE	___iscsym
 		0x58323B	_vsprintf
 		0x5832A0	_strchr
 		0x5832A6	___from_strstr_to_strchr
 		0x58335C	__statusfp
 		0x58336F	__clearfp
 		0x583383	__control87
 		0x5833B8	__controlfp
 		0x5833CE	__fpreset
 		0x5833F8	__abstract_cw
 		0x58348A	__hw_cw
 		0x583513	__abstract_sw
 		0x583550	__CIasin
 		0x583564	_asin
 		0x58361B	_fgets
 		0x583662	$done$19155
 		0x583672	_mbstowcs
 		0x583771	_wcscat
 		0x58379B	_wcscpy
 		0x5837C0	_wcscmp
 		0x5837F5	_wcstombs
 		0x5839A3	_wcsncnt
 		0x5839D2	_free
 		0x583A01	_malloc
 		0x583A13	__nh_malloc
 		0x583A3F	__heap_alloc
 		0x583A75	_fgetc
 		0x583A8F	_getc
 		0x583AA0	__allshl
 		0x583AB0	MORE32
 		0x583ABA	RETZERO
 		0x583ABF	_qsort
 		0x583C13	_shortsort
 		0x583C61	_swap
 		0x583C8D	_bsearch
 		0x583D19	_calloc
 		0x583D96	__cwild
 		0x583E56	_match
 		0x583F97	_add
 		0x583FD2	_sort
 		0x584009	_find
 		0x584091	__setmbcp
 		0x58422A	_getSystemCP
 		0x584274	_CPtoLCID
 		0x5842A7	_setSBCS
 		0x5842D0	_setSBUpLow
 		0x584455	__getmbcp
 		0x584465	___initmbctable
 		0x584481	__setdefaultprecision
 		0x584493	__ms_p5_test_fdiv
 		0x5844D1	__ms_p5_mp_test_fdiv
 		0x5844FA	__forcdecpt
 		0x584554	__cropzeros
 		0x5845A2	__positive
 		0x5845BA	__fassign
 		0x5845F8	__cftoe
 		0x5846FC	__cftof
 		0x5847DA	__cftog
 		0x584875	__cftoe_g
 		0x58489C	__cftof_g
 		0x5848BF	__cfltcvt
 		0x584910	__shift
 		0x584935	__close
 		0x5849E8	__freebuf
 		0x584A13	_fflush
 		0x584A4E	_flush
 		0x584AAA	_flushall
 		0x584AB3	_flsall
 		0x584B20	__openfile
 		0x584C90	__getstream
 		0x584D08	__isctype
 		0x584D80	__allmul
 		0x584D99	hard
 		0x584DB4	__spawnvpe
 		0x584F17	__spawnve
 		0x585060	_comexecmd
 		0x5850B1	__dosmaperr
 		0x585118	___InternalCxxFrameHandler
 		0x5851B3	void FindHandler(struct EHExceptionRecord *,struct EHRegistrationNode *,struct _CONTEXT *,void *,struct _s_FuncInfo const *,unsigned char,int,struct EHRegistrationNode *)
 		0x58535A	void FindHandlerForForeignException(struct EHExceptionRecord *,struct EHRegistrationNode *,struct _CONTEXT *,void *,struct _s_FuncInfo const *,int,int,struct EHRegistrationNode *)
 		0x585402	int TypeMatch(struct _s_HandlerType const *,struct _s_CatchableType const *,struct _s_ThrowInfo const *)
 		0x58545F	___FrameUnwindToState
 		0x585513	void CatchIt(struct EHExceptionRecord *,struct EHRegistrationNode *,struct _CONTEXT *,void *,struct _s_FuncInfo const *,struct _s_HandlerType const *,struct _s_CatchableType const *,struct _s_TryBlockMapEntry const *,int,struct EHRegistrationNode *,unsigned char)
 		0x58558E	void * CallCatchBlock(struct EHExceptionRecord *,struct EHRegistrationNode *,struct _CONTEXT *,struct _s_FuncInfo const *,void *,int,unsigned long)
 		0x58569A	int ExFilterRethrow(struct _EXCEPTION_POINTERS *)
 		0x5856C4	void BuildCatchObject(struct EHExceptionRecord *,struct EHRegistrationNode *,struct _s_HandlerType const *,struct _s_CatchableType const *)
 		0x5858EF	void * AdjustPointer(void *,struct PMD const &)
 		0x585920	__CallSettingFrame@12
 		0x585947	__NLG_Return
 		0x58595F	_NLG_Continue
 		0x5859C2	void unexpected(void)
 		0x585A28	__flsbuf
 		0x585B3D	__output
 		0x585CDC	$NORMAL_STATE$1535
 		0x58627E	_write_char
 		0x5862B3	_write_multi_char
 		0x5862E4	_write_string
 		0x58631C	_get_int_arg
 		0x586329	_get_int64_arg
 		0x586339	_get_short_arg
 		0x586347	__XcptFilter
 		0x586488	_xcptlookup
 		0x5864CB	__wincmdln
 		0x586523	__setenvp
 		0x5865DC	___crtGetEnvironmentStringsA
 		0x58670E	__ioinit
 		0x5868B9	__ioterm
 		0x5868DC	__heap_init
 		0x586918	__heap_term
 		0x58698D	__FF_MSGBANNER
 		0x5869C6	__NMSG_WRITE
 		0x586B19	__GET_RTERRMSG
 		0x586B50	fFYTOX
 		0x586B5D	fFXTOY
 		0x586B61	__fFEXP
 		0x586B6E	fF2X
 		0x586B8F	badP5_fdivr
 		0x586B94	fdivr_done
 		0x586B9B	ExpScaled
 		0x586BA1	expret
 		0x586BA6	negYTOX
 		0x586BB8	evenexp
 		0x586BBE	_rtfor0to0
 		0x586BC3	negYTOXerror
 		0x586BC8	__rtinfpopse
 		0x586BCA	__rtinfnpopse
 		0x586BDA	__fFLN
 		0x586BF4	_rtforln0
 		0x586C04	_rtforloginf
 		0x586C09	fFLOGm
 		0x586C0D	fFLNm
 		0x586C0F	fFYL2Xm
 		0x586C18	_rtforyto0
 		0x586C1D	_rtfor0tox
 		0x586C37	zerotoxdone
 		0x586C38	_rtfor0toneg
 		0x586C52	tranzeropop
 		0x586C54	tranzeronpop
 		0x586C59	tranindfpop
 		0x586C5B	tranindfnpop
 		0x586C60	ExpArgOutOfRange
 		0x586C82	_expbigret
 		0x586C83	zeronpopue
 		0x586C8F	__rtinfpop
 		0x586C91	__rtinfnpop
 		0x586C99	setOVERFLOW
 		0x586CA1	_rtforexpinf
 		0x586CAE	__ffexpm1
 		0x586CF1	_isintTOS
 		0x586D16	_isintTOSret
 		0x586D17	notanint
 		0x586D1E	evenint
 		0x586D25	_usepowhlp
 		0x586D56	noerror
 		0x586D60	__trandisp1
 		0x586DC7	__trandisp2
 		0x586DDE	cwdefault
 		0x586DE2	setcw
 		0x586E53	__rttospopde
 		0x586E58	__rttospop
 		0x586E5A	__rtnospop
 		0x586E5C	__rttosnpop
 		0x586E5D	__rtnospopde
 		0x586E64	__rtzeropop
 		0x586E66	__rtzeronpop
 		0x586E6B	__rtonepop
 		0x586E6D	__rtonenpop
 		0x586E72	__tosnan1
 		0x586E8F	_tossnan1
 		0x586E9D	__nosnan2
 		0x586E9F	__tosnan2
 		0x586EBD	_tossnan2
 		0x586EC4	_tosnan2ret
 		0x586EC7	__nan2
 		0x586EFC	_snan2
 		0x586F03	_nan2ret
 		0x586F06	__rtindfpop
 		0x586F08	__rtindfnpop
 		0x586F19	__rttosnpopde
 		0x586F20	retj
 		0x586F23	__rtchsifneg
 		0x586F29	chsifnegret
 		0x586F30	__startTwoArgErrorHandling
 		0x586F47	__startOneArgErrorHandling
 		0x586F50	_ContinueErrorHandling
 		0x586F81	CW_is_restored
 		0x58711C	__powhlp
 		0x58724C	__d_inttype
 		0x5872B1	__stbuf
 		0x58733E	__ftbuf
 		0x58737B	__fltin
 		0x58748B	___tzset
 		0x5874A0	__tzset
 		0x5876FE	__isindst
 		0x5878AA	_cvtdate
 		0x5879EA	_gmtime
 		0x587AE3	___loctotime_t
 		0x587BA5	__frnd
 		0x587BB7	__handle_qnan1
 		0x587C0A	__handle_qnan2
 		0x587C69	__except1
 		0x587D01	__except2
 		0x587DA6	__raise_exc
 		0x588059	__handle_exc
 		0x588270	__umatherr
 		0x5882F8	__set_errno
 		0x58831E	__get_fname
 		0x588343	__errcode
 		0x588370	__copysign
 		0x588391	__chgsign
 		0x5883B6	__scalb
 		0x5883CC	__logb
 		0x5884B3	__nextafter
 		0x588748	__finite
 		0x58875C	__isnan
 		0x58878A	__fpclass
 		0x58881C	__set_exp
 		0x588845	__get_exp
 		0x588859	__add_exp
 		0x588885	__set_bexp
 		0x5888A9	__sptype
 		0x588903	__decomp
 		0x5889C4	__statfp
 		0x5889D2	__clrfp
 		0x5889E1	__ctrlfp
 		0x588A04	__set_statfp
 		0x588A5A	_realloc
 		0x588B7A	__msize
 		0x588BA3	__input
 		0x5895C8	__hextodec
 		0x589619	__un_inc
 		0x589630	__whiteout
 		0x589660	__cintrindisp2
 		0x58967B	resume2
 		0x58968F	save2arg
 		0x58969E	__cintrindisp1
 		0x5896B8	resume1
 		0x5896CC	save1arg
 		0x5896D4	__ctrandisp2
 		0x58970E	ctranexit
 		0x589715	cintrinexit
 		0x589748	checkinexact
 		0x58976A	restoreCW
 		0x589772	checkrng
 		0x589789	haveunderflow
 		0x5897B7	haveoverflow
 		0x5897E3	haveerror
 		0x589815	aftercopy
 		0x58983B	movretval
 		0x589845	__ctrandisp1
 		0x589871	__fload
 		0x5898A7	fpload
 		0x5898AA	return
 		0x589E8C	unknown_libname_58
 		0x589ED8	unknown_libname_59
 		0x589F24	unknown_libname_60
 		0x589F58	unknown_libname_61
 		0x589F8C	unknown_libname_62
 		0x589FD8	unknown_libname_63
 		0x58A024	unknown_libname_64
 		0x58A058	unknown_libname_65
 		0x58A08C	unknown_libname_66
 		0x58A629	unknown_libname_72
 		0x58A62F	unknown_libname_73
 		0x58A635	unknown_libname_74
 		0x58A638	unknown_libname_75
 		0x58A63B	__fcloseall
 		0x58A693	__mbsnbicoll
 		0x58A6D2	___wtomb_environ
 		0x58A740	__filbuf
 		0x58A819	_wcslen
 		0x58A83C	__set_sbh_threshold
 		0x58A853	___sbh_heap_init
 		0x58A891	___sbh_find_block
 		0x58A8BC	___sbh_free_block
 		0x58ABE7	___sbh_alloc_block
 		0x58AEF0	___sbh_alloc_new_region
 		0x58AFA1	___sbh_alloc_new_group
 		0x58B09C	___sbh_resize_block
 		0x58B392	___sbh_heapmin
 		0x58B463	___sbh_heap_check
 		0x58B7A8	__callnewh
 		0x58B828	__mbspbrk
 		0x58B9A0	__mbsnbcpy
 		0x58BA2A	__strdup
 		0x58BA55	__mbscmp
 		0x58BADC	__mbsdec
 		0x58BB24	__mbsicmp
 		0x58BC92	___crtLCMapStringA
 		0x58BEB6	_strncnt
 		0x58BEE1	___crtGetStringTypeA
 		0x58C02A	__tolower
 		0x58C032	_tolower
 		0x58C0FD	__ZeroTail
 		0x58C146	__IncMan
 		0x58C19C	__RoundMan
 		0x58C228	__CopyMan
 		0x58C243	__FillZeroMan
 		0x58C24F	__IsZeroMan
 		0x58C26A	__ShrMan
 		0x58C2F7	__ld12cvt
 		0x58C48F	__ld12told
 		0x58C536	__atoldbl
 		0x58C591	__fptostr
 		0x58C608	__fltout
 		0x58C66C	___dtold
 		0x58C730	_memcpy
 		0x58C7A0	LeadUp1
 		0x58C7CC	LeadUp2
 		0x58C7F0	LeadUp3
 		0x58C82C	UnwindUp7
 		0x58C834	UnwindUp6
 		0x58C83C	UnwindUp5
 		0x58C844	UnwindUp4
 		0x58C84C	UnwindUp3
 		0x58C854	UnwindUp2
 		0x58C85C	UnwindUp1
 		0x58C86F	UnwindUp0
 		0x58C888	TrailUp0
 		0x58C890	TrailUp1
 		0x58C89C	TrailUp2
 		0x58C8B0	TrailUp3
 		0x58C928	LeadDown1
 		0x58C948	LeadDown2
 		0x58C970	LeadDown3
 		0x58C9C4	UnwindDown7
 		0x58C9CC	UnwindDown6
 		0x58C9D4	UnwindDown5
 		0x58C9DC	UnwindDown4
 		0x58C9E4	UnwindDown3
 		0x58C9EC	UnwindDown2
 		0x58C9F4	UnwindDown1
 		0x58CA07	UnwindDown0
 		0x58CA20	TrailDown0
 		0x58CA28	TrailDown1
 		0x58CA38	TrailDown2
 		0x58CA4C	TrailDown3
 		0x58CA65	__fptrap
 		0x58CA6E	__alloc_osfhnd
 		0x58CB03	__set_osfhnd
 		0x58CB7A	__free_osfhnd
 		0x58CBF4	__get_osfhandle
 		0x58CC31	__open_osfhandle
 		0x58CCCE	__commit
 		0x58CD25	__write
 		0x58CEE9	__sopen
 		0x58D1A2	__mbsrchr
 		0x58D202	__getpath
 		0x58D276	__mbschr
 		0x58D2E9	__dospawn
 		0x58D4C8	__cenvarg
 		0x58D6CC	long __stdcall __CxxUnhandledExceptionFilter(struct _EXCEPTION_POINTERS *)
 		0x58D730	int _ValidateRead(void const *,unsigned int)
 		0x58D74C	int _ValidateWrite(void *,unsigned int)
 		0x58D768	int _ValidateExecute(int (__stdcall*)(void))
 		0x58D780	_strcmp
 		0x58D790	dodwords
 		0x58D7C0	doneeq
 		0x58D7C4	donene
 		0x58D7CC	dopartial
 		0x58D7E8	doword
 		0x58D804	_abort
 		0x58D81B	__lseek
 		0x58D8B5	__getbuf
 		0x58D8F9	__isatty
 		0x58D91F	_wctomb
 		0x58D990	__aulldiv
 		0x58DA00	__aullrem
 		0x58DA86	__ismbbkprint
 		0x58DA97	__ismbbkpunct
 		0x58DAA8	__ismbbalnum
 		0x58DABC	__ismbbalpha
 		0x58DAD0	__ismbbgraph
 		0x58DAE4	__ismbbprint
 		0x58DAF8	__ismbbpunct
 		0x58DB09	__ismbblead
 		0x58DB1A	__ismbbtrail
 		0x58DB2B	__ismbbkana
 		0x58DB52	_x_ismbbtype
 		0x58DEC5	___crtMessageBoxA
 		0x58DF4E	__87except
 		0x58E01E	___strgtold12
 		0x58E4EF	___STRINGTOLD
 		0x58E52E	_ldexp
 		0x58E714	_mbtowc
 		0x58E7DC	_ungetc
 		0x58E84A	___crtCompareStringA
 		0x58EAF2	___crtsetenv
 		0x58EC79	_findenv
 		0x58ECD1	_copy_environ
 		0x58ED38	__read
 		0x58EF30	_strpbrk
 		0x58EF44	listnext
 		0x58EF51	listdone
 		0x58EF54	dstnext
 		0x58EF64	dstdone
 		0x58EF70	__strcmpi
 		0x58EF8C	chk_null
 		0x58EFBE	done
 		0x58EFC3	notclocale
 		0x58EFCC	chk_null2
 		0x58EFF7	done2
 		0x58EFFC	___addl
 		0x58F01D	___add_12
 		0x58F07B	___shl_12
 		0x58F0A9	___shr_12
 		0x58F0D6	___mtold12
 		0x58F19D	_$I10_OUTPUT
 		0x58F430	__chsize
 		0x58F576	_signal
 		0x58F682	HandlerRoutine
 		0x58F6BA	_raise
 		0x58F7E7	_siglookup
 		0x58F82C	___ld12mul
 		0x58FA4C	___multtenpow12
 		0x58FAC8	__setmode
 		0x58FB40	ImmNotifyIME
 		0x58FB46	ImmGetDefaultIMEWnd
 		0x58FB4C	ImmSetCompositionWindow
 		0x590B60	DirectInputCreateA
 		0x5918E0	DirectPlayCreate
 		0x5918E6	timeGetTime
 		0x5918EC	mixerSetControlDetails
 		0x5918F2	mixerGetControlDetailsA
 		0x5918F8	mixerGetLineControlsA
 		0x5918FE	mixerClose
 		0x591904	mixerGetLineInfoA
 		0x59190A	mixerOpen
 		0x591910	mixerGetDevCapsA
 		0x591916	mixerGetNumDevs
 		0x59191C	mciSendCommandA
 		0x591922	joyGetNumDevs_0
 		0x591928	GetFileAttributesA
 		0x59192E	FreeLibrary
 		0x591934	Sleep
 		0x59193A	ExitProcess
 		0x591940	GetModuleHandleA
 		0x591946	IsDBCSLeadByte
 		0x59194C	GlobalAlloc
 		0x591952	GetModuleFileNameA
 		0x591958	QueryPerformanceCounter
 		0x59195E	QueryPerformanceFrequency
 		0x591964	SetThreadPriority
 		0x59196A	SetPriorityClass
 		0x591970	GetThreadPriority
 		0x591976	GetCurrentThread
 		0x59197C	GetPriorityClass
 		0x591982	GetCurrentProcess
 		0x591988	DebugBreak
 		0x59198E	CreateFileA
 		0x591994	SetFilePointer
 		0x59199A	WriteFile
 		0x5919A0	ReadFile
 		0x5919A6	CloseHandle
 		0x5919AC	FindClose
 		0x5919B2	FindNextFileA
 		0x5919B8	FindFirstFileA
 		0x5919BE	CreateThread
 		0x5919C4	TerminateProcess
 		0x5919CA	CreateProcessA
 		0x5919D0	GetStartupInfoA
 		0x5919D6	GetStringTypeExA
 		0x5919DC	CreateEventA
 		0x5919E2	WideCharToMultiByte
 		0x5919E8	MultiByteToWideChar
 		0x5919EE	GetVersionExA
 		0x5919F4	InitializeCriticalSection
 		0x5919FA	DeleteCriticalSection
 		0x591A00	InterlockedIncrement
 		0x591A06	InterlockedDecrement
 		0x591A0C	LeaveCriticalSection
 		0x591A12	EnterCriticalSection
 		0x591A18	IsBadReadPtr
 		0x591A1E	GetDriveTypeA
 		0x591A24	lstrcmpA
 		0x591A2A	GlobalFree
 		0x591A30	GetLastError
 		0x591A36	SetLastError
 		0x591A3C	lstrlenA
 		0x591A42	lstrcpyA
 		0x591A48	VirtualAlloc
 		0x591A4E	GetSystemInfo
 		0x591A54	VirtualFree
 		0x591A5A	DeleteFileA
 		0x591A60	RtlUnwind
 		0x591A66	GetCommandLineA
 		0x591A6C	GetVersion
 		0x591A72	GetTimeZoneInformation
 		0x591A78	GetSystemTime
 		0x591A7E	GetLocalTime
 		0x591A84	HeapFree
 		0x591A8A	HeapAlloc
 		0x591A90	GetCPInfo
 		0x591A96	GetACP
 		0x591A9C	GetOEMCP
 		0x591AA2	UnhandledExceptionFilter
 		0x591AA8	FreeEnvironmentStringsA
 		0x591AAE	FreeEnvironmentStringsW
 		0x591AB4	GetEnvironmentStrings
 		0x591ABA	GetEnvironmentStringsW
 		0x591AC0	SetHandleCount
 		0x591AC6	GetStdHandle
 		0x591ACC	GetFileType
 		0x591AD2	HeapDestroy
 		0x591AD8	HeapCreate
 		0x591ADE	RaiseException
 		0x591AE4	HeapReAlloc
 		0x591AEA	HeapSize
 		0x591AF0	IsBadWritePtr
 		0x591AF6	LCMapStringA
 		0x591AFC	LCMapStringW
 		0x591B02	GetStringTypeA
 		0x591B08	GetStringTypeW
 		0x591B0E	SetStdHandle
 		0x591B14	FlushFileBuffers
 		0x591B1A	GetExitCodeProcess
 		0x591B20	SetUnhandledExceptionFilter
 		0x591B26	IsBadCodePtr
 		0x591B2C	CompareStringA
 		0x591B32	CompareStringW
 		0x591B38	SetEnvironmentVariableA
 		0x591B3E	SetEndOfFile
 		0x591B44	SetConsoleCtrlHandler
 		0x591B4A	DispatchMessageA
 		0x591B50	TranslateMessage
 		0x591B56	PeekMessageA
 		0x591B5C	IsWindow
 		0x591B62	SendMessageA
 		0x591B68	ShowWindow
 		0x591B6E	MoveWindow
 		0x591B74	ReleaseDC
 		0x591B7A	GetDC
 		0x591B80	GetWindowRect
 		0x591B86	SetWindowLongA
 		0x591B8C	GetWindowLongA
 		0x591B92	GetAsyncKeyState
 		0x591B98	SetForegroundWindow
 		0x591B9E	ShowCursor
 		0x591BA4	UpdateWindow
 		0x591BAA	GetClientRect
 		0x591BB0	CreateWindowExA
 		0x591BB6	RegisterClassA
 		0x591BBC	LoadCursorA
 		0x591BC2	LoadIconA
 		0x591BC8	GetSystemMetrics
 		0x591BCE	GetMessageA
 		0x591BD4	SetWindowTextA
 		0x591BDA	MapWindowPoints
 		0x591BE0	DestroyWindow
 		0x591BE6	UnregisterClassA
 		0x591BEC	DefWindowProcA
 		0x591BF2	SetCapture
 		0x591BF8	ReleaseCapture
 		0x591BFE	PostMessageA
 		0x591C04	SetActiveWindow
 		0x591C0A	CharPrevA
 		0x591C10	SetRect
 		0x591C16	GetActiveWindow
 		0x591C1C	GetKeyNameTextA
 		0x591C22	LoadStringA
 		0x591C28	DrawTextA
 		0x591C2E	GetDeviceCaps
 		0x591C34	DeleteObject
 		0x591C3A	CreateSolidBrush
 		0x591C40	CreateFontA
 		0x591C46	SetTextColor
 		0x591C4C	SetBkMode
 		0x591C52	GetTextExtentPoint32A
 		0x591C58	SelectObject
 		0x591C5E	TextOutA
 		0x591C64	SetBkColor
 		0x591C6A	Rectangle
 		0x591C70	GetStockObject
 		0x591C76	RegCloseKey
 		0x591C7C	RegQueryValueExA
 		0x591C82	RegOpenKeyExA
 		0x591C88	CoUninitialize
 		0x591C8E	CoCreateInstance
 		0x591C94	CoInitialize
 		0x591CA0	public: fxTexelDamage::fxTexelDamage(void)
 		0x591CC0	public: fxTexelDamage::~fxTexelDamage(void)
 		0x591CD0	private: void fxTexelDamage::Kill(void)
 		0x591D10	public: bool fxTexelDamage::Init(class modStatic *,class modShader *,int)
 		0x592190	public: void fxTexelDamage::Reset(void)
 		0x5921E0	public: void fxTexelDamage::ApplyDamage(class Vector3 const &,float)
 		0x5928B0	public: Card2D::Card2D(void)
 		0x5928D0	public: void Card2D::Init(class asCamera *,float,float,float,float,float)
 		0x592910	public: void Card2D::SetDimensions(float,float,float,float)
 		0x592A00	public: void Card2D::SetPosition(float,float)
 		0x592A20	public: void Card2D::SetAlpha(float)
 		0x592A80	public: virtual void Card2D::Update(void)
 		0x592A90	private: virtual void Card2D::Cull(void)
 		0x592C50	public: virtual void * Card2D::`scalar deleting destructor'(unsigned int)
 		0x592C80	public: virtual Card2D::~Card2D(void)
 		0x592CC0	public: dgTrailerJoint::dgTrailerJoint(void)
 		0x592CF0	public: virtual dgTrailerJoint::~dgTrailerJoint(void)
 		0x592D10	public: virtual char const * dgTrailerJoint::GetDirName(void)
 		0x592D20	public: void dgTrailerJoint::Init(char const *,class phInertialCS *,class phInertialCS *,class Vector3 const &,class Vector3 const &)
 		0x592E50	public: void dgTrailerJoint::Reset(void)
 		0x592EC0	public: void dgTrailerJoint::SetPosition(class Vector3 const &)
 		0x592FF0	public: void dgTrailerJoint::SetCosFreeLean(void)
 		0x593000	public: void dgTrailerJoint::SetRotate1(class Matrix34 const &)
 		0x593020	public: void dgTrailerJoint::SetRotate2(class Matrix34 const &)
 		0x593040	public: void dgTrailerJoint::SetFrictionLean(float,float,float)
 		0x593070	public: void dgTrailerJoint::SetFrictionRoll(float,float,float)
 		0x5930A0	public: void dgTrailerJoint::SetLeanLimit(float,float)
 		0x5930C0	public: void dgTrailerJoint::SetRollLimit(float,float)
 		0x5930E0	public: void dgTrailerJoint::SetRollLimit(float,float,float)
 		0x593110	public: void dgTrailerJoint::SetRestOrientation(void)
 		0x593170	public: void dgTrailerJoint::SetRestOrientMat(class Matrix34 const &)
 		0x5931B0	public: void dgTrailerJoint::SetRestOrientMat(class Matrix34 const &,class Matrix34 const &)
 		0x593200	public: void dgTrailerJoint::SetForceLimit(float)
 		0x593210	public: void dgTrailerJoint::SetJointForceFlag(void)
 		0x5932B0	public: void dgTrailerJoint::Update(void)
 		0x5942B0	public: void dgTrailerJoint::MoveICS(void)
 		0x5942D0	public: void dgTrailerJoint::BreakJoint(void)
 		0x5942E0	public: void dgTrailerJoint::UnbreakJoint(void)
 		0x5942F0	public: void dgTrailerJoint::DoJointTorque(class Matrix34 const &,class Matrix34 const &,class Matrix34 const &,class Matrix34 const &,float &,float &,class Vector3 &,float &,float &)
 		0x5949B0	public: void dgTrailerJoint::DoJointLimits(float,class Vector3 const &,float,class Vector3 const &,class Vector3 &,class Matrix34 const &,class Matrix34 const &,class Matrix34 const &,class Matrix34 const &,class Matrix34 const &)
 		0x595080	public: virtual void dgTrailerJoint::ComputeInvMassMatrix(class phInertialCS *,class Matrix34 &,class Vector3 const &)const 
 		0x595390	public: void dgTrailerJoint::ComputeInvMassMatrix(class phInertialCS *,class phInertialCS *,class Matrix34 &,class Vector3 const &)
 		0x595970	public: virtual void dgTrailerJoint::FileIO(class datParser &)
 		0x595AD0	public: virtual class Matrix34 & phJoint::GetInvMassMatrix(void)
 		0x595AE0	protected: virtual void asFileIO::AfterLoad(void)
 		0x595AF0	protected: virtual void asFileIO::BeforeSave(void)
 		0x595B00	public: virtual char const * dgTrailerJoint::GetClassName(void)
 		0x595B10	public: virtual bool dgTrailerJoint::Load(void)
 		0x595B20	public: virtual bool dgTrailerJoint::Save(void)
 		0x595B30	public: virtual bool dgTrailerJoint::IsBroken(void)const 
 		0x595B40	public: virtual void * dgTrailerJoint::`scalar deleting destructor'(unsigned int)
 		0x595B70	public: void Vector3::InvScale(float)
 		0x595B90	public: phJoint::phJoint(void)
 		0x595BE0	public: phJoint::phJoint(class phInertialCS *,class phInertialCS *,class Vector3 const &,class Vector3 const &)
 		0x595C10	public: phJoint::phJoint(class phInertialCS *,class phInertialCS *,class Vector3 const &)
 		0x595C40	public: void phJoint::Init(class phInertialCS *,class phInertialCS *,class Vector3 const &)
 		0x595D10	public: void phJoint::Init(class phInertialCS *,class phInertialCS *,class Vector3 const &,class Vector3 const &)
 		0x595DB0	public: void phJoint::Reset(void)
 		0x595DD0	public: void phJoint::Update(void)
 		0x595DF0	public: virtual void phJoint::ComputeInvMassMatrix(void)
 		0x595E90	public: virtual void phJoint::ComputeInvMassMatrix(class phInertialCS *,class Matrix34 &,class Vector3 const &)const 
 		0x595EA0	public: virtual void phJoint::ComputeJointForce(void)
 		0x5960C0	public: virtual void phJoint::ComputeJointPush(void)
 		0x5961F0	public: virtual bool phJoint::IsBroken(void)const 
 		0x596200	public: asViewCS::asViewCS(void)
 		0x596330	public: void asViewCS::SetAzimuth(void)
 		0x596390	public: virtual void asViewCS::Reset(void)
 		0x596500	public: virtual void asViewCS::Update(void)
 		0x596580	public: void asViewCS::UpdatePolar(void)
 		0x5966E0	public: void asViewCS::UpdateRoam(void)
 		0x5967E0	public: void asViewCS::UpdatePOV(void)
 		0x596880	public: void asViewCS::UpdateLookAt(void)
 		0x5968E0	public: void asViewCS::UpdateTrack(void)
 		0x596C80	public: void asViewCS::UpdateStereo(void)
 		0x596DE0	public: virtual void * asViewCS::`scalar deleting destructor'(unsigned int)
 		0x596E10	public: virtual asViewCS::~asViewCS(void)
 		0x596E20	public: asDofCS::asDofCS(void)
 		0x596F10	public: void asDofCS::operator=(class asDofCS const &)
 		0x597050	public: virtual void asDofCS::Reset(void)
 		0x597080	public: void asDofCS::SetTime(float,float,int)
 		0x5970F0	public: virtual void asDofCS::Update(void)
 		0x597750	public: void asDofCS::AddWidgets(class Bank *)
 		0x597760	public: virtual void * asDofCS::`scalar deleting destructor'(unsigned int)
 		0x597790	public: asFileIO::asFileIO(void)
 		0x5977A0	public: virtual asFileIO::~asFileIO(void)
 		0x597800	protected: virtual bool asFileIO::Save(void)
 		0x597890	protected: virtual bool asFileIO::Load(void)
 		0x597940	public: void asFileIO::SetName(char const *)
 		0x597970	protected: virtual char const * asFileIO::GetDirName(void)
 		0x597980	public: virtual void * asFileIO::`scalar deleting destructor'(unsigned int)
 		0x5979B0	protected: virtual void asFileIO::FileIO(class datParser &)
 		0x5979C0	protected: virtual char const * asFileIO::GetClassName(void)
 		0x597A20	public: static bool modModel::ModelAlreadyLoaded(char const *)
 		0x597A40	public: static void modModel::DeleteModelHash(char const *)
 		0x597A70	class modModel * modGetModel(char const *,unsigned int,bool,bool)
 		0x597BD0	void modConvertModel(char const *,char const *,bool)
 		0x597D00	public: void modModel::Draw(class Matrix44 const *,class modShader *,unsigned int)const 
 		0x597EA0	public: void modModel::DrawWithTexGenCoords(class Matrix44 const *,class gfxTexture &,unsigned int)const 
 		0x597F00	public: void modModel::DrawPlain(class Matrix44 const *,unsigned int)const 
 		0x597FB0	public: void modModel::GetBoundingBox(class Vector3 &,class Vector3 &,class Matrix34 *)const 
 		0x598190	public: int modModel::GetAdjunctCount(void)const 
 		0x5981C0	public: class modShader * modModel::CopyShaders(void)const 
 		0x598230	public: class Vector3 & modModel::GetPosition(class Vector3 &,int)const 
 		0x598290	public: void modModel::SetPosition(class Vector3 const &,int)const 
 		0x5982F0	private: bool modModel::LoadAscii(class datTokenizer &)
 		0x5990F0	private: bool modModel::LoadBinary(class datBinTokenizer &)
 		0x5999C0	private: bool modModel::SaveToBinary(class datTokenizer &,class Stream *)
 		0x59A1E0	void UnderscoreSpaces(char *,int)
 		0x59A210	private: bool modModel::SaveToAscii(class datBinTokenizer &,class Stream *)
 		0x59AAD0	protected: datRefCount::datRefCount(void)
 		0x59AAE0	protected: virtual datRefCount::~datRefCount(void)
 		0x59AAF0	public: int datRefCount::IncRef(void)const 
 		0x59AB00	public: int datRefCount::DecRef(void)const 
 		0x59AB20	protected: virtual void * datRefCount::`scalar deleting destructor'(unsigned int)
 		0x59AB80	public: ltLight::ltLight(void)
 		0x59ABC0	public: ltLight::~ltLight(void)
 		0x59ABD0	public: static void ltLight::ShutdownLights(void)
 		0x59ABF0	public: void ltLight::Default(void)
 		0x59AC40	public: void ltLight::Random(void)
 		0x59ACB0	public: void ltLight::Draw(float)
 		0x59AD90	public: void ltLight::DrawGlow(class Vector3 const &)
 		0x59AE30	public: static void ltLight::DrawGlowBegin(void)
 		0x59AEF0	public: static void ltLight::DrawGlowEnd(void)
 		0x59AFB0	public: void ltLight::DrawHighlight(class Vector3 const &,class Matrix34 const &)
 		0x59B370	j_nullsub_249
 		0x59B380	nullsub_249
 		0x59B390	public: static void ltLight::SetUpGfxLightBegin(class Vector3 const &)
 		0x59B3E0	public: static int ltLight::GetNumPointLights(void)
 		0x59B3F0	public: static class ltLight * ltLight::GetPointLight(int)
 		0x59B410	public: static class ltLight * ltLight::GetClosestLight(void)
 		0x59B460	public: static void ltLight::SetUpGfxLightEnd(void)
 		0x59B5B0	public: void ltLight::SetUpGfxLight(void)
 		0x59B740	public: bool ltLight::SetGfxLight(struct gfxLight &,class Vector3 const &)
 		0x59B990	public: void ltLight::Illuminate(class Vector3 &,class Vector3 &,class Vector3 &)
 		0x59BA50	public: float ltLight::ComputeIntensity(class Vector3 const &,float)
 		0x59BB70	public: float ltLight::ComputeDistance(class Vector3 const &)
 		0x59BBB0	public: void ltLight::SetUpProjection(class ltProjection &)
 		0x59BCA0	public: void ltLight::FileIO(class datParser &)
 		0x59BD80	public: ltFlare::ltFlare(void)
 		0x59BDB0	public: void ltFlare::Random(void)
 		0x59BE80	public: ltLensFlare::ltLensFlare(int)
 		0x59BF80	public: ltLensFlare::~ltLensFlare(void)
 		0x59BFA0	public: void ltLensFlare::DrawBegin(void)
 		0x59C0C0	public: void ltLensFlare::DrawEnd(void)
 		0x59C1C0	public: void ltLensFlare::Draw(class Vector3 &,class Vector3 &,float)
 		0x59C510	public: ltProjection::ltProjection(int)
 		0x59C580	public: ltProjection::~ltProjection(void)
 		0x59C5B0	public: void ltProjection::MakeOrthoMatrix(class Vector3 const &,class Vector3 const &,class Vector3 const &,float)
 		0x59C770	public: void ltProjection::DrawBegin(class Matrix34 const &)
 		0x59C950	public: void ltProjection::DrawEnd(void)
 		0x59C9C0	public: void ltProjection::DrawMultiStageBegin(int,class Matrix34 const &)
 		0x59CB20	public: void ltProjection::DrawMultiStageEnd(int)
 		0x59CB80	public: void ltProjection::OffScreenBegin(bool)
 		0x59CE10	public: void ltProjection::OffScreenEnd(void)
 		0x59D030	public: void ltProjection::DrawAmbient(class Vector3 const &)
 		0x59D230	public: void ltProjection::DrawDebug(void)
 		0x59D350	public: aiCableCarAudio::aiCableCarAudio(void)
 		0x59D3A0	public: virtual aiCableCarAudio::~aiCableCarAudio(void)
 		0x59D400	public: void aiCableCarAudio::Init(class Vector3 *,float *)
 		0x59D440	public: void aiCableCarAudio::Reset(void)
 		0x59D450	public: virtual void aiCableCarAudio::UnAssignSounds(int)
 		0x59D460	public: virtual void aiCableCarAudio::UpdateAudio(void)
 		0x59D490	public: int aiCableCarAudio::UpdateAudio(float)
 		0x59D530	public: virtual void aiCableCarAudio::AssignSounds(void)
 		0x59D660	public: aiSubwayAudio::aiSubwayAudio(void)
 		0x59D680	public: virtual aiSubwayAudio::~aiSubwayAudio(void)
 		0x59D690	public: void aiSubwayAudio::Activate(int)
 		0x59D6D0	public: void aiSubwayAudio::Deactivate(int)
 		0x59D710	public: void aiSubwayAudio::Update(float)
 		0x59D790	public: vehWheelCheap::vehWheelCheap(void)
 		0x59D860	public: virtual void vehWheelCheap::Reset(void)
 		0x59D890	public: void vehWheelCheap::Init(class Vector3 *,class aiVehicleData *,class phInertialCS *)
 		0x59D970	public: virtual void vehWheelCheap::Update(void)
 		0x59E280	public: virtual void * vehWheelCheap::`scalar deleting destructor'(unsigned int)
 		0x59E2B0	public: aiCableCarAudioData::aiCableCarAudioData(void)
 		0x59E340	public: aiCableCarAudioData::~aiCableCarAudioData(void)
 		0x59E350	public: void aiCableCarAudioData::Stop(void)
 		0x59E380	public: class AudSoundBase * aiCableCarAudioData::GetGoPtr(void)
 		0x59E390	public: class AudSoundBase * aiCableCarAudioData::GetStopPtr(void)
 		0x59E3A0	public: class AudSoundBase * aiCableCarAudioData::GetLoopPtr(void)
 		0x59E3B0	public: class AudSoundBase * aiCableCarAudioData::GetGetSpeedPtr(void)
 		0x59E3C0	public: class AudSoundBase * aiCableCarAudioData::GetCrossIntersectionPtr(void)
 		0x59E3D0	public: void aiCableCarAudioData::UpdatePlay(float,float,float)
 		0x59E580	public: void aiCableCarAudioData::UpdateState(float,float)
 		0x59E630	public: void aiCableCarAudioData::AssignSounds(int)
 		0x59E6A0	public: void aiCableCarAudioData::UnAssignSounds(void)
 		0x59E7E0	public: mmCompCity::mmCompCity(void)
 		0x59E810	public: virtual mmCompCity::~mmCompCity(void)
 		0x59E8A0	public: void mmCompCity::Init(char *,int,int,int)
 		0x59E910	public: void mmCompCity::InitTitle(float,float,float,float,struct LocString *,struct LocString *,struct LocString *,struct LocString *)
 		0x59E980	public: virtual void mmCompCity::Reset(void)
 		0x59E990	public: virtual void mmCompCity::Update(void)
 		0x59E9A0	public: void mmCompCity::SetSubwidgetGeometry(void)
 		0x59EA00	public: void mmCompCity::SetTitleGeometry(void)
 		0x59EA20	public: virtual void mmCompCity::SetPosition(class mmTextNode *,int,float)
 		0x59EA60	public: virtual void mmCompCity::Highlight(class mmTextNode *,int)
 		0x59EAB0	public: virtual void mmCompCity::Box(int,class mmTextNode *,int)
 		0x59EAE0	public: virtual void mmCompCity::SetGeometry(float,float,float,float)
 		0x59EB10	public: virtual void mmCompCity::Cull(void)
 		0x59EB20	public: virtual void * mmCompCity::`scalar deleting destructor'(unsigned int)
 		0x59EB50	public: virtual mmCompBase::~mmCompBase(void)
 		0x59EB60	public: virtual void mmCompBase::DisableBlt(void)
 		0x59EB70	public: virtual void mmCompBase::SetBltXY(float,float)
 		0x59EB90	public: virtual void mmCompBase::Action(union eqEvent)
 		0x59EBA0	public: virtual void mmCompBase::CaptureAction(union eqEvent)
 		0x59EBB0	public: virtual void mmCompBase::Switch(int)
 		0x59EBC0	public: virtual void mmCompBase::Action(union eqEvent,float,float,int)
 		0x59EBD0	public: virtual void mmCompBase::EvalMouseXY(float,float)
 		0x59EBE0	public: virtual void mmCompBase::Highlight(class mmTextNode *,int)
 		0x59EBF0	public: virtual void mmCompBase::Box(int,class mmTextNode *,int)
 		0x59EC00	public: virtual void mmCompBase::SetGeometry(float,float,float,float)
 		0x59EC20	public: virtual void * mmCompBase::`scalar deleting destructor'(unsigned int)
 		0x59EC50	public: mmCompReplay::mmCompReplay(void)
 		0x59EC70	public: virtual mmCompReplay::~mmCompReplay(void)
 		0x59ECD0	public: void mmCompReplay::Init(char *)
 		0x59ECF0	public: void mmCompReplay::InitTitle(float,float,float,float,struct LocString *)
 		0x59ED30	public: virtual void mmCompReplay::Reset(void)
 		0x59ED40	public: virtual void mmCompReplay::Update(void)
 		0x59ED50	public: void mmCompReplay::SetSubwidgetGeometry(void)
 		0x59ED70	public: void mmCompReplay::SetTitleGeometry(void)
 		0x59ED90	public: virtual void mmCompReplay::SetPosition(class mmTextNode *,int,float)
 		0x59EDD0	public: virtual void mmCompReplay::Highlight(class mmTextNode *,int)
 		0x59EDF0	public: virtual void mmCompReplay::Box(int,class mmTextNode *,int)
 		0x59EE20	public: virtual void mmCompReplay::SetGeometry(float,float,float,float)
 		0x59EE50	public: virtual void mmCompReplay::Cull(void)
 		0x59EE60	public: virtual void * mmCompReplay::`scalar deleting destructor'(unsigned int)
 		0x59EE90	public: mmCompRaceRecord::mmCompRaceRecord(void)
 		0x59EED0	public: virtual mmCompRaceRecord::~mmCompRaceRecord(void)
 		0x59EF70	public: void mmCompRaceRecord::Init(int,char *,char *,char *,char *,char *,int,int)
 		0x59EFF0	public: void mmCompRaceRecord::InitTitle(float,float,float,float,struct LocString *,struct LocString *,struct LocString *,struct LocString *,struct LocString *,struct LocString *,int)
 		0x59F060	public: void mmCompRaceRecord::LoadBitmap(char *)
 		0x59F0B0	public: virtual void mmCompRaceRecord::Reset(void)
 		0x59F0C0	public: virtual void mmCompRaceRecord::Update(void)
 		0x59F0D0	public: void mmCompRaceRecord::SetSubwidgetGeometry(void)
 		0x59F1B0	public: virtual void mmCompRaceRecord::SetGeometry(float,float,float,float)
 		0x59F1E0	public: void mmCompRaceRecord::SelectIfRaceType(int,int)
 		0x59F220	public: virtual void mmCompRaceRecord::SetPosition(class mmTextNode *,int,float)
 		0x59F2C0	public: virtual void mmCompRaceRecord::Cull(void)
 		0x59F300	public: virtual void * mmCompRaceRecord::`scalar deleting destructor'(unsigned int)
 		0x59F330	public: mmCompDRecord::mmCompDRecord(void)
 		0x59F370	public: virtual mmCompDRecord::~mmCompDRecord(void)
 		0x59F420	public: void mmCompDRecord::Init(int,char *,float,char *,int,int,int)
 		0x59F500	public: void mmCompDRecord::InitTitle(float,float,float,float,struct LocString *,struct LocString *,struct LocString *,struct LocString *,struct LocString *,int)
 		0x59F570	public: void mmCompDRecord::LoadBitmap(char *)
 		0x59F5E0	public: virtual void mmCompDRecord::Reset(void)
 		0x59F5F0	public: virtual void mmCompDRecord::Update(void)
 		0x59F620	public: void mmCompDRecord::SetSubwidgetGeometry(void)
 		0x59F6E0	public: virtual void mmCompDRecord::SetPosition(class mmTextNode *,int,float)
 		0x59F780	public: virtual void mmCompDRecord::SetGeometry(float,float,float,float)
 		0x59F7B0	public: virtual void mmCompDRecord::SetBltXY(float,float)
 		0x59F7F0	public: virtual void mmCompDRecord::Cull(void)
 		0x59F880	public: virtual void * mmCompDRecord::`scalar deleting destructor'(unsigned int)
 		0x59F8B0	public: virtual void mmCompDRecord::DisableBlt(void)
 		0x59F8C0	public: mmCompRoster::mmCompRoster(void)
 		0x59F940	public: virtual mmCompRoster::~mmCompRoster(void)
 		0x59FA00	public: void mmCompRoster::Init(char *,char *,char *,unsigned long,int,int)
 		0x59FAE0	public: void mmCompRoster::InitTitle(float,float,float,float,struct LocString *,struct LocString *,struct LocString *,struct LocString *,int)
 		0x59FAF0	public: void mmCompRoster::LoadBitmap(char *)
 		0x59FB50	public: void mmCompRoster::LoadTeamBitmap(char *)
 		0x59FB90	public: virtual void mmCompRoster::Reset(void)
 		0x59FBA0	public: virtual void mmCompRoster::Update(void)
 		0x59FBE0	public: void mmCompRoster::SetError(void)
 		0x59FC10	public: void mmCompRoster::SetReady(int)
 		0x59FC50	public: void mmCompRoster::SetSubwidgetGeometry(void)
 		0x59FCB0	public: virtual void mmCompRoster::SetPosition(class mmTextNode *,int,float)
 		0x59FD30	public: virtual void mmCompRoster::SetGeometry(float,float,float,float)
 		0x59FD60	public: virtual void mmCompRoster::SetBltXY(float,float)
 		0x59FD90	public: virtual void mmCompRoster::Cull(void)
 		0x59FE20	public: void mmCompRoster::SetName(char *)
 		0x59FE60	public: void mmCompRoster::SetColor(char *)
 		0x59FE70	public: void mmCompRoster::SetCar(char *)
 		0x59FEB0	public: void mmCompRoster::SetTeam(int)
 		0x59FEF0	public: virtual void * mmCompRoster::`scalar deleting destructor'(unsigned int)
 		0x59FF20	public: virtual void mmCompBase::Reset(void)
 		0x59FF30	public: virtual void mmCompBase::Update(void)
 		0x59FF40	public: void audControl::Init(enum audManager::AUDTYPE,class audManager *)
 		0x59FFA0	public: class audControl * audControl::Create(enum audManager::AUDTYPE,class audManager *)
 		0x59FFD0	public: void audControl::SetMaxConcurrent(int)
 		0x5A0010	public: void audControl::Update(int)
 		0x5A0060	public: int audControl::Add(class audObject *,int)
 		0x5A00C0	public: bool audControl::Remove(class audObject *,int)
 		0x5A0180	public: class audManager * audControl::GetManager(void)
 		0x5A0190	public: bool audControl::MoveToActive(enum audManager::AUDTYPE,class audObject *)
 		0x5A0290	public: bool audControl::MoveFromActive(enum audManager::AUDTYPE,class audObject *)
 		0x5A0300	public: class audObject * audControl::FindObjectByHandle(int)
 		0x5A03B0	public: int audControl::GetObjectHandle(class audObject *)
 		0x5A03C0	public: class audObject * audControl::FindActiveObjectByHandle(int)
 		0x5A0420	public: void audControl::ResetAutoHandle(int)
 		0x5A0430	public: void audControl::SetHandle(int)
 		0x5A0440	public: int audControl::GetHandle(void)
 		0x5A0450	public: int audControl::Count(void)
 		0x5A0490	public: void audControl::SetPath(char const *)
 		0x5A04E0	public: char * audControl::GetPath(void)
 		0x5A04F0	public: void audControl::SetAssetDbId(int)
 		0x5A0500	public: int audControl::GetAssetDbId(void)
 		0x5A0510	public: void audControl::SetVolume(float,int)
 		0x5A05B0	public: void audControl::SetPan(float,int)
 		0x5A0650	public: void audControl::SetPitch(float,int)
 		0x5A06F0	public: float audControl::GetVolume(int)
 		0x5A0750	public: float audControl::GetPan(int)
 		0x5A07B0	public: float audControl::GetPitch(int)
 		0x5A0810	public: bool audControl::Play(int)
 		0x5A0870	public: bool audControl::PlayRandom(int)
 		0x5A08D0	public: bool audControl::Stop(int)
 		0x5A0940	public: bool audControl::PauseResume(bool,int)
 		0x5A09B0	public: void audControl::SetPosition(struct _audvector3_ *,int)
 		0x5A09F0	public: void audControl::Enable3DMode(int)
 		0x5A0A90	public: void audControl::Disable3DMode(int)
 		0x5A0B30	public: struct _audvector3_ * audControl::GetPosition(int)
 		0x5A0B60	public: void audControl::Destroy(void)
 		0x5A0BF0	public: void audControl::FreeAndDestroy(void)
 		0x5A0C20	public: void audControl::SetControlFlags(enum audControl::AUDCONTROLFLAGS,enum audControl::AUDCONTROLFLAGS)
 		0x5A0C40	public: int audControl::GetControlFlags(void)
 		0x5A0C50	public: void audControl::SetPriority(int)
 		0x5A0C80	public: int audControl::GetPriority(void)
 		0x5A0C90	public: void audControl::StopPCEchoBuffers(void)
 		0x5A0CF0	public: void audControl::SetVolPCEchoBuffers(float)
 		0x5A0D60	public: class audManager * audManager::Create(int,int,int,int,int,int,int,int,int,int,int,enum audManager::SOUNDFLAG)
 		0x5A0F80	public: void audManager::RestartAudio(int,int,int)
 		0x5A0F90	public: void audManager::ShutDownAudio(void)
 		0x5A0FE0	public: void audManager::Destroy(void)
 		0x5A0FF0	private: bool audManager::InitControlStruct(class audSoundHeap *,struct _controlptrs_ *,int)
 		0x5A1060	public: void audManager::Enable(bool)
 		0x5A1090	public: bool audManager::IsEnabled(void)
 		0x5A10B0	public: void audManager::Update(int)
 		0x5A1160	public: int audManager::AddHead(class audHead *)
 		0x5A11B0	public: bool audManager::RemoveHead(class audHead *)
 		0x5A1270	public: class audHead * audManager::GetActiveHead(int)
 		0x5A12E0	public: int audManager::AddControl(enum audManager::AUDTYPE,class audControl *)
 		0x5A1380	public: bool audManager::RemoveControl(enum audManager::AUDTYPE,class audControl *)
 		0x5A1430	public: bool audManager::MoveToActive(enum audManager::AUDTYPE,class audControl *)
 		0x5A1560	public: bool audManager::MoveFromActive(enum audManager::AUDTYPE,class audControl *)
 		0x5A15F0	public: bool audManager::MoveActiveToTop(enum audManager::AUDTYPE,class audControl *)
 		0x5A16B0	public: bool audManager::MoveActiveToBottom(enum audManager::AUDTYPE,class audControl *)
 		0x5A1730	public: bool audManager::StopAllSounds(enum audManager::AUDTYPE)
 		0x5A1810	public: void audManager::FreeAndDestroyAllSounds(void)
 		0x5A18E0	public: int audManager::CountSounds(enum audManager::AUDTYPE)
 		0x5A1950	public: int audManager::CountActiveSounds(enum audManager::AUDTYPE)
 		0x5A19C0	public: void audManager::SetVolAllSounds(enum audManager::AUDTYPE,float)
 		0x5A1AB0	public: float audManager::GetMasterVolume(enum audManager::AUDTYPE)
 		0x5A1B10	public: void audManager::SetSoundFlags(enum audManager::SOUNDFLAG,enum audManager::SOUNDFLAG)
 		0x5A1B40	public: bool audManager::IsSoundFlags(enum audManager::SOUNDFLAG)
 		0x5A1B60	public: void audManager::SetMaxConcurrent(enum audManager::AUDTYPE,int)
 		0x5A1BC0	public: class audControl * audManager::GetControlListPtr(enum audManager::AUDTYPE)
 		0x5A1C20	public: class audControl * audManager::GetActiveControlListPtr(enum audManager::AUDTYPE)
 		0x5A1C80	public: class audControl * audManager::AllocControl(enum audManager::AUDTYPE)
 		0x5A1D20	public: class audTimeNode * audManager::AllocTimeNode(void)
 		0x5A1DA0	public: class audStream * audManager::AllocStreamNode(void)
 		0x5A1E00	public: class audHead * audManager::AllocHeadNode(void)
 		0x5A1E60	public: class audFX * audManager::AllocFXNode(void)
 		0x5A1EC0	public: class audFileSystem * audManager::AllocFileNode(void)
 		0x5A1F20	public: void audManager::FreeControl(enum audManager::AUDTYPE,class audControl *)
 		0x5A1FA0	public: void audManager::FreeTimeNode(class audTimeNode *)
 		0x5A1FF0	public: void audManager::FreeStreamNode(class audStream *)
 		0x5A2040	public: void audManager::FreeHeadNode(class audHead *)
 		0x5A2090	public: void audManager::FreeFXNode(class audFX *)
 		0x5A20E0	public: void audManager::FreeFileNode(class audFileSystem *)
 		0x5A2130	public: void audObject::Init(void)
 		0x5A21C0	public: void audObject::Destroy(void)
 		0x5A2230	public: void audObject::SetControl(class audControl *)
 		0x5A2240	public: class audControl * audObject::GetControl(void)
 		0x5A2250	public: class audSoundBuffer * audObject::GetBuffer(void)
 		0x5A2260	public: void audObject::SetBuffer(class audSoundBuffer *)
 		0x5A2270	public: class audObject * audObject::CreateEmptyObject(enum audManager::AUDTYPE,class audManager *)
 		0x5A2470	public: class audObject * audObject::CreateFromSoundBank(enum audManager::AUDTYPE,class audSoundBankHdr *,int,int,int,class audManager *)
 		0x5A24E0	public: class audObject * audObject::CreateVoiceOverFromFile(enum audManager::AUDTYPE,class audManager *,char *,char *,unsigned long)
 		0x5A2500	public: class audObject * audObject::CreateFromFile(enum audManager::AUDTYPE,class audManager *,char *,char *,unsigned long)
 		0x5A2610	public: class audObject * audObject::CreateStreamFromFile(enum audManager::AUDTYPE,class audManager *,int,char *,char *)
 		0x5A26B0	public: class audObject * audObject::CreateDuplicate(class audObject *)
 		0x5A2700	public: void audObject::SetType(enum audManager::AUDTYPE)
 		0x5A2710	public: enum audManager::AUDTYPE audObject::GetType(void)
 		0x5A2720	public: void audObject::SetHandle(int)
 		0x5A2730	public: int audObject::GetHandle(void)
 		0x5A2740	public: class audStream * audObject::CreateStreamControl(int)
 		0x5A2770	public: class audStream * audObject::GetStreamControl(void)
 		0x5A2780	public: class audFX * audObject::CreateFXControl(void)
 		0x5A27A0	public: class audFX * audObject::GetFXControl(void)
 		0x5A27B0	public: void audObject::StopPCEchoBuffer(void)
 		0x5A27D0	public: void audObject::SetVolPCEchoBuffer(float)
 		0x5A27F0	public: class audFileSystem * audObject::GetFile(void)
 		0x5A2800	public: class audManager * audObject::GetManager(void)
 		0x5A2810	public: bool audObject::Update(int)
 		0x5A2990	public: enum audObject::AUD_OBJECTSTATUS audObject::GetStatus(void)
 		0x5A29C0	public: bool audObject::PauseResume(bool)
 		0x5A29D0	public: bool audObject::Play(void)
 		0x5A2A30	public: bool audObject::Stop(void)
 		0x5A2A60	public: bool audObject::SetVolume(float)
 		0x5A2B60	public: bool audObject::SetPitch(float)
 		0x5A2BC0	public: bool audObject::SetPan(float)
 		0x5A2C20	public: void audObject::SetPriority(int)
 		0x5A2C50	public: int audObject::GetPriority(void)
 		0x5A2C60	public: void audObject::SetCreatedBufferFlag(bool)
 		0x5A2C70	public: bool audObject::GetCreatedBufferFlag(void)
 		0x5A2C80	public: void audObject::SetNbrChannels(int)
 		0x5A2C90	public: void audObject::SetNbrSamplesPerSec(int)
 		0x5A2CA0	public: void audObject::SetBitsPerSample(int)
 		0x5A2CB0	public: void audObject::SetTotalSize(int)
 		0x5A2CC0	public: void audObject::SetFlags(enum audObject::AUD_OBJECTFLAGS,enum audObject::AUD_OBJECTFLAGS)
 		0x5A2CE0	public: enum audObject::AUD_OBJECTFLAGS audObject::GetFlags(void)
 		0x5A2CF0	public: void audObject::SetDefaults(struct _soundattribs_ *)
 		0x5A2D40	public: void audObject::SetDefaultVolume(float)
 		0x5A2E00	public: void audObject::SetDefaultPitch(float)
 		0x5A2E20	public: void audObject::SetDefaultPan(float)
 		0x5A2E40	public: void audObject::Set3DPosition(struct _audvector3_ *)
 		0x5A2E70	public: void audObject::Set3DVelocity(struct _audvector3_ *)
 		0x5A2EA0	public: float audObject::GetVolume(void)
 		0x5A2EB0	public: float audObject::GetPitch(void)
 		0x5A2EC0	public: float audObject::GetPan(void)
 		0x5A2ED0	public: struct _audvector3_ * audObject::Get3D(void)
 		0x5A2EE0	public: float audObject::GetDefaultVolume(void)
 		0x5A2EF0	public: float audObject::GetDefaultPitch(void)
 		0x5A2F00	public: float audObject::GetDefaultPan(void)
 		0x5A2F10	public: struct _audvector3_ * audObject::Get3DPosition(void)
 		0x5A2F20	public: struct _audvector3_ * audObject::Get3DVelocity(void)
 		0x5A2F30	public: class audSoundBankHdr * audObject::GetSoundBank(void)
 		0x5A2F40	public: int audObject::GetBankHandle(void)
 		0x5A2F50	public: int audObject::GetNChannels(void)
 		0x5A2F60	public: int audObject::GetSamplesPerSec(void)
 		0x5A2F70	public: int audObject::GetBitsPerSample(void)
 		0x5A2F80	public: int audObject::GetTotalSize(void)
 		0x5A2F90	public: void audObject::RewindFile(void)
 		0x5A2FA0	public: EchoEffect::EchoEffect(void)
 		0x5A2FE0	public: EchoEffect::~EchoEffect(void)
 		0x5A30A0	public: int EchoEffect::Enable(unsigned long,struct IDirectSoundBuffer *)
 		0x5A3120	public: void EchoEffect::Disable(void)
 		0x5A3150	public: void EchoEffect::SetDelayTime(float)
 		0x5A3280	public: void EchoEffect::Update(void)
 		0x5A32F0	private: void EchoEffect::UpdatePlay(void)
 		0x5A33B0	private: void EchoEffect::UpdateStop(void)
 		0x5A3460	private: void EchoEffect::UpdateVolume(void)
 		0x5A3510	private: void EchoEffect::UpdatePitch(void)
 		0x5A35C0	public: void EchoEffect::QueuePlay(unsigned long)
 		0x5A3620	public: void EchoEffect::QueueStop(void)
 		0x5A3650	public: void EchoEffect::Stop(void)
 		0x5A3660	public: void EchoEffect::SetFrequency(float)
 		0x5A3730	public: void EchoEffect::CalculatePan(float)
 		0x5A3790	public: void EchoEffect::SetVolume(float)
 		0x5A37C0	public: void EchoEffect::QueueVolume(float)
 		0x5A3810	public: void EchoEffect::QueueFrequency(unsigned long)
 		0x5A3850	public: EffectBase::~EffectBase(void)
 		0x5A3860	public: class audFX * audFX::Create(class audManager *,class audObject *)
 		0x5A3890	public: void audFX::Destroy(void)
 		0x5A38C0	public: class EchoEffect * audFX::EnablePCEcho(unsigned long,int)
 		0x5A3970	public: void audSound::Init(void)
 		0x5A3990	public: void audSound::Destroy(void)
 		0x5A39E0	public: class audSoundBuffer * audSound::CreateDuplicateSoundBuffer(class audSound *)
 		0x5A3AC0	public: int audSound::OpenSoundFile(int)
 		0x5A3B20	public: class audSoundBuffer * audSound::CreateSoundBufferFromFile(char *,char *,enum audSoundBuffer::SOUNDBUFFERTYPE,int,unsigned long)
 		0x5A3F10	public: int audSound::WriteWaveDataToBuffer(int,int *)
 		0x5A4210	public: class audSoundBuffer * audSound::CreateSoundBufferFromMemory(void *,enum audSoundBuffer::SOUNDBUFFERTYPE,void * *)
 		0x5A4220	public: bool audSound::Update(int)
 		0x5A4310	public: bool audSound::Play(void)
 		0x5A4440	public: enum audObject::AUD_OBJECTSTATUS audSound::GetStatus(void)
 		0x5A4490	public: bool audSound::Stop(void)
 		0x5A44E0	public: bool audSound::SetVolume(float)
 		0x5A4530	public: bool audSound::SetPitch(float)
 		0x5A45A0	public: bool audSound::SetPan(float)
 		0x5A45F0	public: bool audSound::PauseResume(bool)
 		0x5A4680	public: bool audSound::CloseSoundFile(void)
 		0x5A46B0	public: void audMIDI::Init(void)
 		0x5A46F0	public: bool audMIDI::LoadMIDIFile(char *,int,void * *)
 		0x5A47D0	public: bool audMIDI::Update(int)
 		0x5A47E0	public: enum audObject::AUD_OBJECTSTATUS audMIDI::GetStatus(void)
 		0x5A4870	public: bool audMIDI::Play(void)
 		0x5A48B0	public: bool audMIDI::Stop(void)
 		0x5A48E0	public: bool audMIDI::SetVolume(float)
 		0x5A4920	public: bool audMIDI::SetPitch(float)
 		0x5A4930	public: bool audMIDI::SetPan(float)
 		0x5A4990	public: bool audMIDI::PauseResume(bool)
 		0x5A49F0	public: bool audMIDI::SetTempo(float)
 		0x5A4A40	public: void audMIDI::Destroy(void)
 		0x5A4A70	public: int audMIDI::GetTrackTime(void)
 		0x5A4A90	public: int audMIDI::GetSeqEndPosition(int *)
 		0x5A4AC0	public: int audMIDI::GetSeqStartPosition(int *)
 		0x5A4AF0	public: bool audMIDI::GetTrackInfo(void)
 		0x5A4B70	public: int audMIDI::GetNumSeqTracks(void)
 		0x5A4BC0	public: bool audMIDI::SetSeqPosition(int)
 		0x5A4C00	public: int audMIDI::GetSeqPosition(int *)
 		0x5A4C70	public: int audMIDI::GetMIDIHandle(void)
 		0x5A4C80	public: class audStream * audStream::Create(class audObject *)
 		0x5A4CC0	public: void audStream::Init(void)
 		0x5A4CD0	public: void audStream::Destroy(void)
 		0x5A4CF0	public: bool audStream::Update(int)
 		0x5A4E00	public: bool audStream::CloseStream(void)
 		0x5A4E60	public: int audStream::GetCurrentCursor(void)
 		0x5A4E70	public: void audStream::SetBufferSize(int)
 		0x5A4E80	public: int audStream::GetBufferSize(void)
 		0x5A4E90	public: void audStream::SetFileInfo(void *)
 		0x5A4EA0	public: bool audStream::IsFinished(void)
 		0x5A4EB0	public: void audStream::SetVolume(float)
 		0x5A4EC0	public: void audStream::SetLooping(bool)
 		0x5A4ED0	public: DirSnd::DirSnd(void)
 		0x5A4F30	public: DirSnd::~DirSnd(void)
 		0x5A4FD0	public: void DirSnd::DeInit(void)
 		0x5A5080	public: static class DirSnd * DirSnd::Init(unsigned long,unsigned char,bool,char *)
 		0x5A5160	public: int DirSnd::Init3DListener(float,float,float,float,float)
 		0x5A5170	void UpperCase(char *)
 		0x5A51C0	public: int DirSnd::IsDSDeviceInList(struct _GUID *)
 		0x5A5210	int __stdcall DSEnumProc(struct _GUID *,char *,char *,void *)
 		0x5A5390	public: void DirSnd::SetDeviceRating(struct tag_dsdevdesc *)
 		0x5A5510	public: int DirSnd::EnumDSDevices(void)
 		0x5A5530	public: virtual int DirSnd::InitPrimarySoundBuffer(unsigned long,unsigned char,char *)
 		0x5A5630	protected: int DirSnd::CreatePrimaryInterfaceAndBuffer(struct _DSBUFFERDESC *)
 		0x5A5770	public: void DirSnd::ClearDSDeviceList(void)
 		0x5A57B0	int FormatCodeToWFX(unsigned long,struct tWAVEFORMATEX *)
 		0x5A5860	public: void DirSnd::SetPrimaryBufferFormat(unsigned long,unsigned char)
 		0x5A5950	public: void DirSnd::ScanAvailableDSFormats(void)
 		0x5A5A30	public: char * DirSnd::TranslateDSError(long)
 		0x5A5BB0	public: void DirSnd::SetBitDepth(int)
 		0x5A5BD0	public: char * * DirSnd::GetDeviceNames(void)
 		0x5A5C00	public: unsigned int DirSnd::GetNum3DHallBufs(void)
 		0x5A5C30	public: void audList::Init(void)
 		0x5A5C40	public: class audList * audList::LinkNext(class audList *)
 		0x5A5CB0	public: class audList * audList::LinkPrev(class audList *)
 		0x5A5CD0	public: class audList * audList::GetNext(void)
 		0x5A5CE0	public: class audList * audList::GetPrev(void)
 		0x5A5CF0	public: class audList * audList::SetNext(class audList *)
 		0x5A5D10	public: class audList * audList::SetPrev(class audList *)
 		0x5A5D30	public: bool audList::Unlink(void)
 		0x5A5D60	public: int audList::Count(void)
 		0x5A5D80	public: void * audList::FindObjectAt(int)
 		0x5A5DA0	public: class audList * audList::FindObject(void *)
 		0x5A5DE0	public: int audList::FindObjectPos(void *)
 		0x5A5E20	public: void audMemObj::audMemObjFree(void)
 		0x5A5E30	public: static class audMemObj * audMemMgr::audAlloc(int)
 		0x5A5E70	public: static bool audMemMgr::audFree(class audMemObj *)
 		0x5A5E90	public: class audSoundHeap * audSoundHeap::Create(class audSoundHeap *,int)
 		0x5A5EB0	public: class audSoundHeap * audSoundHeap::CreateNodeList(class audSoundHeap *,int,int)
 		0x5A5F90	public: class audSoundBuffer * audSoundHeap::ReserveBuffer(int)
 		0x5A6010	public: bool audSoundHeap::ReleaseBuffer(class audSoundBuffer *)
 		0x5A6080	public: void audSoundHeap::Destroy(void)
 		0x5A6090	public: bool audSoundHeap::SetBottomOfTopStack(void *)
 		0x5A60D0	public: bool audSoundHeap::SetTopOfBottomStack(void *)
 		0x5A6110	public: class audSoundBuffer * audSoundHeap::GetSoundBufferList(void)
 		0x5A6120	public: void * audSoundHeap::GetTop(void)
 		0x5A6130	public: void * audSoundHeap::GetBotttomOfTopStack(void)
 		0x5A6140	public: void * audSoundHeap::GetTopOfBottomStack(void)
 		0x5A6150	public: void * audSoundHeap::GetBottom(void)
 		0x5A6160	public: class audSoundBuffer * audSoundBuffer::Create(enum audSoundBuffer::SOUNDBUFFERTYPE,int)
 		0x5A61F0	public: void audSoundBuffer::Init(enum audSoundBuffer::SOUNDBUFFERTYPE,int,void *)
 		0x5A6240	public: void audSoundBuffer::Destroy(void)
 		0x5A6260	public: int audSoundBuffer::GetSize(void)
 		0x5A6270	public: enum audSoundBuffer::SOUNDBUFFERTYPE audSoundBuffer::GetType(void)
 		0x5A6280	public: bool audSoundBuffer::BytesAdded(int)
 		0x5A6300	public: bool audSoundBuffer::BytesRemoved(int)
 		0x5A6370	public: void audSoundBuffer::SetIndex1(int)
 		0x5A63A0	public: void audSoundBuffer::SetIndex2(int)
 		0x5A63D0	public: void audSoundBuffer::SetExtra(int)
 		0x5A63E0	public: void audSoundBuffer::SetSize(int)
 		0x5A63F0	public: void audSoundBuffer::SetType(enum audSoundBuffer::SOUNDBUFFERTYPE)
 		0x5A6400	public: int audSoundBuffer::GetIndex1(void)
 		0x5A6410	public: int audSoundBuffer::GetIndex2(void)
 		0x5A6420	public: int audSoundBuffer::GetExtra(void)
 		0x5A6430	public: void * audSoundBuffer::GetDataPtr(void)
 		0x5A6440	public: void audSoundBuffer::SetDataPtr(void *)
 		0x5A6450	public: struct adpcm_state * audSoundBuffer::GetAdpcmState(void)
 		0x5A6460	public: void audSoundBuffer::SetAdpcmState(struct adpcm_state *)
 		0x5A6470	public: void audSoundBuffer::SetIndexes(int,int)
 		0x5A64B0	public: bool audSoundBuffer::IsFull(void)
 		0x5A64D0	public: bool audSoundBuffer::IsEmpty(void)
 		0x5A64E0	public: int audSoundBuffer::Used(void)
 		0x5A64F0	public: int audSoundBuffer::Unused(void)
 		0x5A6500	public: class audHead * audHead::Create(class audManager *)
 		0x5A6530	public: void audHead::Init(void)
 		0x5A65A0	public: void audHead::Destroy(void)
 		0x5A65B0	public: void audHead::SetHandle(int)
 		0x5A65C0	public: int audHead::GetHandle(void)
 		0x5A65D0	public: void audHead::SetHeadPosition(struct _audvector3_ *)
 		0x5A65F0	public: struct _audvector3_ * audHead::GetHeadPosition(void)
 		0x5A6600	public: void audHead::SetHeadVelocity(struct _audvector3_ *)
 		0x5A6620	public: struct _audvector3_ * audHead::GetHeadVelocity(void)
 		0x5A6630	public: void audHead::SetHeadFacingDir(struct _audvector3_ *,bool)
 		0x5A6660	public: struct _audvector3_ * audHead::GetHeadFacingDir(void)
 		0x5A6670	public: void audHead::SetHeadTF(struct _audvector3_ *,struct _audvector3_ *)
 		0x5A66A0	public: void audHead::SetHeadLimits(struct _audvector3_ *,struct _audvector3_ *)
 		0x5A6740	public: void audHead::SetHeadMinLimit(float)
 		0x5A6750	public: bool audHead::GetHeadVolumePanPitch(struct _audvector3_ *,struct _audvector3_ *,float *,float *,float *)
 		0x5A6930	public: class audFileSystem * audFileSystem::Create(class audManager *)
 		0x5A6960	public: void audFileSystem::Init(void)
 		0x5A6980	public: void audFileSystem::Destroy(void)
 		0x5A69A0	public: bool audFileSystem::FileOpenRead(char *,char *,bool)
 		0x5A6B10	public: void * audFileSystem::GetFileHandle(void)
 		0x5A6B20	public: void audFileSystem::FileClose(void)
 		0x5A6B40	public: void audFileSystem::FileSeek(int,int)
 		0x5A6B90	public: int audFileSystem::GetFileSize(void)
 		0x5A6BB0	public: int audFileSystem::FileRead(void *,int)
 		0x5A6BE0	public: bool audFileSystem::IsOpen(void)
 		0x5A6BF0	public: bool audFileSystem::IsPersistent(void)
 		0x5A6C00	public: char * audFileSystem::GetName(void)
 		0x5A6C10	public: char * audFileSystem::GetPath(void)
 		0x5A6C20	public: bool audRedbook::Update(int)
 		0x5A6C30	public: enum audObject::AUD_OBJECTSTATUS audRedbook::GetStatus(void)
 		0x5A6CB0	public: bool audRedbook::Play(void)
 		0x5A6D00	public: bool audRedbook::Stop(void)
 		0x5A6D30	public: bool audRedbook::SetVolume(float)
 		0x5A6D40	public: bool audRedbook::SetPitch(float)
 		0x5A6D50	public: bool audRedbook::SetPan(float)
 		0x5A6D60	public: bool audRedbook::PauseResume(bool)
 		0x5A6DF0	public: void audRedbook::Destroy(void)
 		0x5A6E00	public: bool audMixer::Update(int)
 		0x5A6E10	public: enum audObject::AUD_OBJECTSTATUS audMixer::GetStatus(void)
 		0x5A6E20	public: bool audMixer::Play(void)
 		0x5A6E30	public: bool audMixer::Stop(void)
 		0x5A6E40	public: bool audMixer::SetVolume(float)
 		0x5A6E50	public: class audSoundBuffer * audMixer::CreateDuplicateMixerBuffer(class audMixer *)
 		0x5A6E60	public: class audSoundBuffer * audMixer::CreateMixerBufferFromFile(char *,char *,enum audSoundBuffer::SOUNDBUFFERTYPE,int)
 		0x5A6E70	public: bool audMixer::SetPitch(float)
 		0x5A6E80	public: bool audMixer::SetPan(float)
 		0x5A6E90	public: bool audMixer::Set3D(struct _audvector3_ *)
 		0x5A6EA0	public: bool audCD::Update(int)
 		0x5A6EB0	public: enum audObject::AUD_OBJECTSTATUS audCD::GetStatus(void)
 		0x5A6EC0	public: bool audCD::Play(void)
 		0x5A6ED0	public: bool audCD::Stop(void)
 		0x5A6EE0	public: bool audCD::SetVolume(float)
 		0x5A6EF0	public: bool audCD::SetPitch(float)
 		0x5A6F00	public: bool audCD::SetPan(float)
 		0x5A6F10	public: bool audCD::PauseResume(bool)
 		0x5A6F20	public: void audCDObject::Init(void)
 		0x5A6FD0	public: int audCDObject::GetFramesBetween(struct _cd_position_ *,struct _cd_position_ *)
 		0x5A7060	public: int audCDObject::GetTrackTime(void)
 		0x5A70A0	public: int audCDObject::GetCDEndPosition(struct _cd_position_ *)
 		0x5A70F0	public: int audCDObject::GetCDStartPosition(struct _cd_position_ *)
 		0x5A7140	public: bool audCDObject::GetTrackInfo(int)
 		0x5A7290	public: int audCDObject::GetNumCDTracks(void)
 		0x5A72E0	public: bool audCDObject::SetCDPosition(struct _cd_position_ *)
 		0x5A7370	public: int audCDObject::GetCDPosition(struct _cd_position_ *)
 		0x5A7430	public: void audSoundBankHdr::Init(void)
 		0x5A7460	public: void audSoundBankHdr::Destroy(void)
 		0x5A7470	public: class audSoundBankHdr * audSoundBankHdr::CreateEmptyBank(void * *)
 		0x5A7480	public: int audSoundBankHdr::AddFromMemory(void *,class audSoundBankHdr *)
 		0x5A7490	public: class audSoundBankHdr * audSoundBankHdr::CreateFromFile(char *,void * *,void * *)
 		0x5A74A0	public: class audSoundBankHdr * audSoundBankHdr::CreateFromMemory(void *,int,void *,int,struct _bank_attrib *,int,void * *)
 		0x5A74B0	public: int audSoundBankHdr::GetNumberOfAttribs(void)
 		0x5A74C0	public: int audSoundBankHdr::GetBankHandle(void)
 		0x5A74D0	public: int audSoundBankHdr::GetSoundIndex(char *)
 		0x5A74E0	public: struct IDirectSoundBuffer * EffectBase::CreateDSoundBuffer(unsigned long,struct IDirectSoundBuffer *)
 		0x5A7590	public: short EffectBase::OriginalBufferPlaying(short)
 		0x5A7600	void adpcm_decoder(char const * const,short * const,int,struct adpcm_state *)
 		0x5A7710	public: mmCNRSpeech::mmCNRSpeech(void)
 		0x5A7740	public: mmCNRSpeech::~mmCNRSpeech(void)
 		0x5A7800	public: void mmCNRSpeech::Play(char *)
 		0x5A78B0	public: void mmCNRSpeech::Play(int)
 		0x5A7930	public: bool mmCNRSpeech::LoadGroup(char *,int)
 		0x5A7B40	nullsub_70
 		0x5A7B50	private: bool mmCNRSpeech::SetReadState(char *)
 		0x5A7C90	private: int mmCNRSpeech::locstrnicmp(char *,char *)
 		0x5A7CC0	public: dgRagdoll::dgRagdoll(void)
 		0x5A7D70	public: class Matrix34 & dgRagdoll::GetMatrix(void)
 		0x5A7D80	public: void dgRagdoll::Init(class dgRagdollData const &,class crKinematics &,class Matrix34 *)
 		0x5A7ED0	public: dgRagdoll::~dgRagdoll(void)
 		0x5A7EF0	public: void dgRagdoll::Deactivate(void)
 		0x5A7F00	public: void dgRagdoll::ResetGoals(void)
 		0x5A7F10	public: void dgRagdoll::StartRagdoll(void)
 		0x5A7F60	public: void dgRagdoll::StopRagdoll(void)
 		0x5A7F70	public: void dgRagdoll::Reset(void)
 		0x5A7FB0	public: void dgRagdoll::Update(void)
 		0x5A8030	public: void dgRagdoll::ApplyPushVelocity(class Vector3 &)
 		0x5A80B0	public: dgRagdollData::dgRagdollData(void)
 		0x5A8170	public: void dgRagdollData::FileIO(class datParser &)
 		0x5A81D0	public: dgLink::dgLink(void)
 		0x5A8200	public: void dgLink::Init(class dgLinkData &,class crIKGoal &,class Vector3 &,class dgRagdoll &)
 		0x5A8220	public: void dgLink::Reset(void)
 		0x5A8250	public: void dgLink::ResetGoal(void)
 		0x5A8270	public: void dgLink::SetMode(int)
 		0x5A82A0	public: void dgLink::Update(void)
 		0x5A82E0	public: void dgLink::UpdateFree(void)
 		0x5A8540	public: void dgLink::Bounce(class Vector3 &,class Vector3 &)
 		0x5A8620	public: void dgLink::UpdateGrasp(void)
 		0x5A8630	public: void dgLink::UpdateDamping(void)
 		0x5A87B0	public: void dgLink::UpdateTendon(void)
 		0x5A8890	public: dgLinkData::dgLinkData(void)
 		0x5A88E0	public: void dgLinkData::FileIO(class datParser &)
 		0x5A89D0	__mkdir
 		0x5A8AAD	__itoa
 		0x5A8ADA	_xtoa
 		0x5A8B36	__ltoa
 		0x5A8B60	__ultoa
 		0x5A8B7B	__i64toa
 		0x5A8BAC	_x64toa@20
 		0x5A8C32	__ui64toa
 		0x5A8C4D	__strupr
 		0x5A8CEB	__toupper
 		0x5A8CF3	_toupper
 		0x5A8DC0	DirectSoundCreate
 		0x5A8DC6	DirectSoundEnumerateA
 		0x5A8DCC	midiOutSetVolume
 		0x5A8DD2	CreateDirectoryA
 		0x5A8DF3	?Main@@YAHXZ_SEH
 		0x5A8E29	SEH_4016D0
 		0x5A8E54	?BeginPhase@@YAX_N@Z_SEH
 		0x5A8E69	?InitAudioManager@@YAX_N@Z_SEH
 		0x5A8F22	??0mmGameManager@@QAE@XZ_SEH
 		0x5A8F3F	??1mmGameManager@@UAE@XZ_SEH
 		0x5A9048	??0mmPlayer@@QAE@XZ_SEH
 		0x5A9129	??1mmPlayer@@UAE@XZ_SEH
 		0x5A9149	?Init@mmPlayer@@QAEXPAD0PAVmmGame@@@Z_SEH
 		0x5A9168	??0mmReplayManager@@QAE@XZ_SEH
 		0x5A917A	??1mmReplayManager@@UAE@XZ_SEH
 		0x5A93C5	??0mmInterface@@QAE@XZ_SEH
 		0x5A942B	??1mmInterface@@UAE@XZ_SEH
 		0x5A943D	?MessageCallback@mmInterface@@QAEXPAX0@Z_SEH
 		0x5A9457	?LimitToHostCars@mmInterface@@AAEXVstring@@@Z_SEH
 		0x5A9469	?GetRaceName@mmInterface@@AAEPADW4dgGameMode@@HPAD@Z_SEH
 		0x5A94E1	?HOFFillRecords@mmInterface@@AAEXPAD@Z_SEH
 		0x5A94F6	?PlayerFillStats@mmInterface@@AAEXXZ_SEH
 		0x5A950B	?PlayerFillRecords@mmInterface@@AAEXPAD@Z_SEH
 		0x5A9520	?PlayerFillCrashRecords@mmInterface@@AAEXPAD@Z_SEH
 		0x5A9535	?PlayerResolveScore@mmInterface@@AAEXXZ_SEH
 		0x5A9547	?ShowSessions@mmInterface@@AAEXXZ_SEH
 		0x5A9559	?CreatePlayer@mmInterface@@AAEHH@Z_SEH
 		0x5A956B	?RefreshPlayers@mmInterface@@AAEXXZ_SEH
 		0x5A957D	?GetSessionData@mmInterface@@AAEXUNETSESSION_DESC@@@Z_SEH
 		0x5A958F	?LobbyCreate@mmInterface@@AAEHXZ_SEH
 		0x5A95A4	?PlayUIMusic@mmInterface@@AAEXXZ_SEH
 		0x5A95B6	?RefreshMe@mmInterface@@AAEXXZ_SEH
 		0x5A9608	??0mmGame@@QAE@XZ_SEH
 		0x5A9688	?Init@mmGame@@UAEHXZ_SEH
 		0x5A96DA	??1mmGame@@UAE@XZ_SEH
 		0x5A96FB	?init_gizmo_mgr@@YAPAVgizSailboatMgr@@PAVmmGame@@PBD1@Z_SEH
 		0x5A971B	?init_gizmo_mgr@@YAPAVgizBridgeMgr@@PAVmmGame@@PBD1@Z_SEH
 		0x5A973B	?init_gizmo_mgr@@YAPAVgizTrainMgr@@PAVmmGame@@PBD1@Z_SEH
 		0x5A975B	?init_gizmo_mgr@@YAPAVgizFerryMgr@@PAVmmGame@@PBD1@Z_SEH
 		0x5A977B	?init_gizmo_mgr@@YAPAVgizParkedCarMgr@@PAVmmGame@@PBD1@Z_SEH
 		0x5A9798	??0mmSingleStunt@@QAE@XZ_SEH
 		0x5A97D0	??1mmSingleStunt@@UAE@XZ_SEH
 		0x5A97E5	?InitMyPlayer@mmSingleStunt@@UAEXXZ_SEH
 		0x5A97FA	?InitNewEvent@mmSingleStunt@@QAEXXZ_SEH
 		0x5A9817	?InitGameObjects@mmSingleStunt@@UAEXXZ_SEH
 		0x5A9829	?UpdateEvade@mmSingleStunt@@AAEXXZ_SEH
 		0x5A983B	?UpdateJump@mmSingleStunt@@AAEXXZ_SEH
 		0x5A984D	?UpdateChase@mmSingleStunt@@AAEXXZ_SEH
 		0x5A985F	?UpdateFrogger@mmSingleStunt@@AAEXXZ_SEH
 		0x5A9871	?UpdateCorner@mmSingleStunt@@AAEXXZ_SEH
 		0x5A9883	?UpdateBlitz@mmSingleStunt@@AAEXXZ_SEH
 		0x5A9895	?UpdateStop@mmSingleStunt@@AAEXXZ_SEH
 		0x5A98AA	?NextRace@mmSingleStunt@@UAEXXZ_SEH
 		0x5A98BF	?RegisterFinish@mmSingleStunt@@QAEHH@Z_SEH
 		0x5A98E6	??1mmSingleBlitz@@UAE@XZ_SEH
 		0x5A98FB	?Init@mmSingleBlitz@@UAEHXZ_SEH
 		0x5A9910	?InitMyPlayer@mmSingleBlitz@@UAEXXZ_SEH
 		0x5A9930	?InitGameObjects@mmSingleBlitz@@UAEXXZ_SEH
 		0x5A9945	?RegisterFinish@mmSingleBlitz@@AAEHXZ_SEH
 		0x5A9966	??1mmSingleCircuit@@UAE@XZ_SEH
 		0x5A997B	?Init@mmSingleCircuit@@UAEHXZ_SEH
 		0x5A9990	?InitMyPlayer@mmSingleCircuit@@UAEXXZ_SEH
 		0x5A99B0	?InitGameObjects@mmSingleCircuit@@UAEXXZ_SEH
 		0x5A99C2	?UpdateOpponentStatus@mmSingleCircuit@@QAEXXZ_SEH
 		0x5A99DC	?FinishMessage@mmSingleCircuit@@AAEXHH@Z_SEH
 		0x5A99F1	?RegisterFinish@mmSingleCircuit@@AAEHXZ_SEH
 		0x5A9A16	??1mmSingleRace@@UAE@XZ_SEH
 		0x5A9A2B	?Init@mmSingleRace@@UAEHXZ_SEH
 		0x5A9A40	?InitMyPlayer@mmSingleRace@@UAEXXZ_SEH
 		0x5A9A60	?InitGameObjects@mmSingleRace@@UAEXXZ_SEH
 		0x5A9A72	?UpdateOpponentStatus@mmSingleRace@@QAEXXZ_SEH
 		0x5A9A8C	?FinishMessage@mmSingleRace@@AAEXHH@Z_SEH
 		0x5A9AA1	?RegisterFinish@mmSingleRace@@AAEHXZ_SEH
 		0x5A9AC6	??1mmSingleRoam@@UAE@XZ_SEH
 		0x5A9ADB	?InitMyPlayer@mmSingleRoam@@UAEXXZ_SEH
 		0x5A9AF0	?InitGameObjects@mmSingleRoam@@UAEXXZ_SEH
 		0x5A9B16	??1mmMultiBlitz@@UAE@XZ_SEH
 		0x5A9B2B	?InitMyPlayer@mmMultiBlitz@@UAEXXZ_SEH
 		0x5A9B4B	?InitGameObjects@mmMultiBlitz@@UAEXXZ_SEH
 		0x5A9B6B	?InitNetworkPlayers@mmMultiBlitz@@UAEXXZ_SEH
 		0x5A9B96	??1mmMultiCircuit@@UAE@XZ_SEH
 		0x5A9BAB	?InitMyPlayer@mmMultiCircuit@@UAEXXZ_SEH
 		0x5A9BCB	?InitGameObjects@mmMultiCircuit@@UAEXXZ_SEH
 		0x5A9BEB	?InitNetworkPlayers@mmMultiCircuit@@UAEXXZ_SEH
 		0x5A9C24	??0mmMultiCR@@QAE@XZ_SEH
 		0x5A9C60	??1mmMultiCR@@UAE@XZ_SEH
 		0x5A9C75	?InitMyPlayer@mmMultiCR@@UAEXXZ_SEH
 		0x5A9CD7	?InitGameObjects@mmMultiCR@@UAEXXZ_SEH
 		0x5A9CF7	?InitNetworkPlayers@mmMultiCR@@UAEXXZ_SEH
 		0x5A9D09	?LoadSets@mmMultiCR@@QAEHPAD@Z_SEH
 		0x5A9D1B	?SendLobbyResults@mmMultiCR@@QAEXKHH@Z_SEH
 		0x5A9D46	??1mmMultiRoam@@UAE@XZ_SEH
 		0x5A9D5B	?InitMyPlayer@mmMultiRoam@@UAEXXZ_SEH
 		0x5A9D70	?InitGameObjects@mmMultiRoam@@UAEXXZ_SEH
 		0x5A9D90	?InitNetworkPlayers@mmMultiRoam@@UAEXXZ_SEH
 		0x5A9DB6	??1mmMultiRace@@UAE@XZ_SEH
 		0x5A9DCB	?InitMyPlayer@mmMultiRace@@UAEXXZ_SEH
 		0x5A9DEB	?InitGameObjects@mmMultiRace@@UAEXXZ_SEH
 		0x5A9E0B	?InitNetworkPlayers@mmMultiRace@@UAEXXZ_SEH
 		0x5A9EE3	??0mmPopup@@QAE@PAVmmGame@@MMMM@Z_SEH
 		0x5A9F85	??0vehCar@@QAE@H@Z_SEH
 		0x5A9FCF	??1vehCar@@UAE@XZ_SEH
 		0x5A9FFA	?Init@vehCar@@QAEXPBDHH_N@Z_SEH
 		0x5AA00F	?InitAudio@vehCar@@QAEXPBDH@Z_SEH
 		0x5AA02B	?GetInstance@lvlMaterialMgr@@SAAAV1@XZ_SEH
 		0x5AA111	??0mmHUD@@QAE@XZ_SEH
 		0x5AA1E9	??1mmHUD@@UAE@XZ_SEH
 		0x5AA22A	?Init@mmHUD@@QAEXPADPAVmmPlayer@@H@Z_SEH
 		0x5AA23C	??0mmTimer@@QAE@XZ_SEH
 		0x5AA259	??0mmArrow@@QAE@XZ_SEH
 		0x5AA26B	??1mmArrow@@UAE@XZ_SEH
 		0x5AA293	??1mmExternalView@@UAE@XZ_SEH
 		0x5AA2C1	?Init@mmHudMap@@QAEXPAVMatrix34@@PAVmmGame@@PAD@Z_SEH
 		0x5AA2D8	??1mmCarRoadFF@@UAE@XZ_SEH
 		0x5AA31C	??0mmRainAudio@@QAE@XZ_SEH
 		0x5AA38C	??0mmDashView@@QAE@XZ_SEH
 		0x5AA3FC	??1mmDashView@@UAE@XZ_SEH
 		0x5AA40E	?LoadPkg@mmDashView@@AAEXPAD@Z_SEH
 		0x5AA436	??0mmExternalView@@QAE@XZ_SEH
 		0x5AA448	??1RadialGauge@@UAE@XZ_SEH
 		0x5AA46B	?Init@mmViewMgr@@QAEXPAVmmHUD@@PAVmmHudMap@@PAVmmPlayer@@@Z_SEH
 		0x5AA488	??1mmIcons@@UAE@XZ_SEH
 		0x5AA4AB	??0mmAmbientAudio@@QAE@PAVmmPlayer@@@Z_SEH
 		0x5AA4E1	??0mmCDPlayer@@QAE@XZ_SEH
 		0x5AA503	??1mmCDPlayer@@UAE@XZ_SEH
 		0x5AA51B	?LoadMusic@mmSingleRaceMusicData@@UAE_NPAD@Z_SEH
 		0x5AA538	?UpdateRewards@mmGameSingle@@IAE_NXZ_SEH
 		0x5AA55B	?LoadAmbientSFX@mmGameMusicData@@AAE_NPAD@Z_SEH
 		0x5AA58E	??0mmWaypoints@@QAE@XZ_SEH
 		0x5AA5A0	??1mmWaypoints@@UAE@XZ_SEH
 		0x5AA5B5	?InitStatic@mmWaypoints@@QAEXPAVmmPlayer@@HI@Z_SEH
 		0x5AA5C7	?ReInit@mmWaypoints@@QAEXHPADI@Z_SEH
 		0x5AA5D9	?SaveCSV@mmWaypoints@@QAEHPAD@Z_SEH
 		0x5AA622	?LoadCSV@mmWaypoints@@QAEHPADH@Z_SEH
 		0x5AA64E	??0mmWPHUD@@QAE@XZ_SEH
 		0x5AA676	??1mmWPHUD@@UAE@XZ_SEH
 		0x5AA6AC	?Init@mmWPHUD@@QAEXHPAH0H@Z_SEH
 		0x5AA6D4	??0mmCircuitHUD@@QAE@XZ_SEH
 		0x5AA6FC	??1mmCircuitHUD@@UAE@XZ_SEH
 		0x5AA75E	?Init@mmCircuitHUD@@QAEXXZ_SEH
 		0x5AA7AD	??0mmCRHUD@@QAE@XZ_SEH
 		0x5AA7FC	??1mmCRHUD@@UAE@XZ_SEH
 		0x5AA85E	?Init@mmCRHUD@@QAEXPAVMatrix34@@PADW4mmCRGameClass@@@Z_SEH
 		0x5AA870	??1mmCollideHUD@@UAE@XZ_SEH
 		0x5AA8A6	?Init@mmCollideHUD@@QAEXHPAH0H@Z_SEH
 		0x5AA8BB	?LoadMusic@mmSingleRoamMusicData@@UAE_NPAD@Z_SEH
 		0x5AA92B	??0mmGameMulti@@QAE@XZ_SEH
 		0x5AA990	??1mmGameMulti@@UAE@XZ_SEH
 		0x5AA9B0	?BootStrapCars@mmGameMulti@@QAEXXZ_SEH
 		0x5AA9C2	?SendLobbyResults@mmGameMulti@@QAEXHIM@Z_SEH
 		0x5AA9F1	??0mmNetObject@@QAE@XZ_SEH
 		0x5AAA29	??0mmWaypointObject@@QAE@AAVVector4@@PADHMHM@Z_SEH
 		0x5AAA53	??0RadialGauge@@QAE@XZ_SEH
 		0x5AAA68	??0mmWaypointInstance@@QAE@XZ_SEH
 		0x5AAA7A	??0mmCheckpointInstance@@QAE@XZ_SEH
 		0x5AAA8C	??0mmBillInstance@@QAE@XZ_SEH
 		0x5AAA9E	??0mmPowerupInstance@@QAE@XZ_SEH
 		0x5AAADC	??0dgBangerActive@@QAE@XZ_SEH
 		0x5AAAFC	??1dgBangerActive@@UAE@XZ_SEH
 		0x5AAB29	??0dgBangerActiveManager@@QAE@XZ_SEH
 		0x5AAB3B	??1dgBangerActiveManager@@UAE@XZ_SEH
 		0x5AAB82	??0dgBangerDataManager@@QAE@XZ_SEH
 		0x5AABBE	??1dgBangerDataManager@@UAE@XZ_SEH
 		0x5AABF4	?InitBound@dgBangerData@@QAEXXZ_SEH
 		0x5AAC08	??0dgBangerData@@QAE@XZ_SEH
 		0x5AAC28	??1dgBangerData@@UAE@XZ_SEH
 		0x5AAC61	?RequestBanger@dgUnhitBangerInstance@@SAPAV1@PBDH@Z_SEH
 		0x5AAC73	??1dgBangerManager@@UAE@XZ_SEH
 		0x5AAC88	?Init@dgBangerManager@@QAEXH@Z_SEH
 		0x5AACA8	??0dgHitBangerInstance@@QAE@XZ_SEH
 		0x5AACC8	?LoadCityTimeWeatherLighting@@YAXXZ_SEH
 		0x5AACDA	??0cityLevel@@QAE@XZ_SEH
 		0x5AACEC	??0dgRoadDecalInstance@@QAE@PBDABVdgPath@@@Z_SEH
 		0x5AACFE	??1dgRoadDecalInstance@@QAE@XZ_SEH
 		0x5AAD52	?Load@cityLevel@@UAEXPBD@Z_SEH
 		0x5AAD67	cityLevel_LoadCustomPlacedProps_SEH
 		0x5AAD8B	?LoadBinary@sdlPage16@@SAPAV1@PAVStream@@@Z_SEH
 		0x5AADBE	?LoadBinary@lvlSDL@@QAE_NPBD@Z_SEH
 		0x5AADD8	??1fxShardManager@@UAE@XZ_SEH
 		0x5AADED	?Init@fxShardManager@@QAEXHPAVmodShader@@H@Z_SEH
 		0x5AAE08	??1asLineSparks@@UAE@XZ_SEH
 		0x5AAE28	??0asParticles@@QAE@XZ_SEH
 		0x5AAE3A	??1asParticles@@UAE@XZ_SEH
 		0x5AAE5B	?Init@ptxGlass@@QAEXHHPAVgfxTexture@@@Z_SEH
 		0x5AAE86	?GetGeomSet@lvlInstance@@KAHPBD0H@Z_SEH
 		0x5AAE9B	?LoadBoundOnLastEntry@lvlInstance@@QAE_NPBD@Z_SEH
 		0x5AAEB0	?BeginGeom@lvlInstance@@QAE_NPBD0H@Z_SEH
 		0x5AAED0	?InitBoundTerrain@lvlInstance@@QAE_NPBD@Z_SEH
 		0x5AAEF0	?InitBoundTerrainLocal@lvlInstance@@QAE_NPBD@Z_SEH
 		0x5AAF05	?InitGhostBound@lvlInstance@@QAE_NPAVphBound@@PBVVector3@@H@Z_SEH
 		0x5AAF51	?CreateTempBounds@lvlInstance@@KAXXZ_SEH
 		0x5AAF68	??0lvlSky@@QAE@XZ_SEH
 		0x5AAF7A	?Init@lvlSky@@QAEXPBDMMMH@Z_SEH
 		0x5AAF98	??0lvlLevel@@QAE@XZ_SEH
 		0x5AAFAA	??1lvlLevel@@UAE@XZ_SEH
 		0x5AAFD6	?LoadInstances@lvlLevel@@UAE_NPBD0@Z_SEH
 		0x5AAFEB	?CreateInstance@lvlMaterialMgr@@SAAAV1@XZ_SEH
 		0x5AB000	??0lvlMaterialMgr@@IAE@XZ_SEH
 		0x5AB015	?Load@lvlMaterialMgr@@UAEPAVphMaterial@@PAVdatAsciiTokenizer@@@Z_SEH
 		0x5AB02B	?Load@dgPath@@SAPAV1@PAVStream@@@Z_SEH
 		0x5AB03D	??1dgPathSet@@UAE@XZ_SEH
 		0x5AB066	?Create@lvlMultiRoomInstance@@SAXPAVlvlInstance@@H@Z_SEH
 		0x5AB078	??0lvlMultiRoomInstance@@AAE@PAVlvlInstance@@PAUlvlMultiRoomState@@H@Z_SEH
 		0x5AB0A3	??0dgPhysManager@@QAE@XZ_SEH
 		0x5AB0B5	??1dgPhysManager@@UAE@XZ_SEH
 		0x5AB0D3	??0dgBoundGeometry@@QAE@XZ_SEH
 		0x5AB0E5	??1dgBoundGeometry@@QAE@XZ_SEH
 		0x5AB102	??0dgBoundBox@@QAE@XZ_SEH
 		0x5AB114	??1dgBoundBox@@QAE@XZ_SEH
 		0x5AB131	??0dgBoundHotdog@@QAE@XZ_SEH
 		0x5AB143	??1dgBoundHotdog@@QAE@XZ_SEH
 		0x5AB160	??0dgBoundSphere@@QAE@XZ_SEH
 		0x5AB172	??1dgBoundSphere@@QAE@XZ_SEH
 		0x5AB18B	?Init@phBoundGeometry@@QAEXHHHH@Z_SEH
 		0x5AB1A3	?Load@phBoundGeometry@@QAE_NPBDPBVVector3@@@Z_SEH
 		0x5AB1B8	?LoadBinary@phBoundGeometry@@QAE_NPBD@Z_SEH
 		0x5AB1CD	?GhostSection@phBoundGeometry@@QAE_NPBV1@PBVVector3@@HMM@Z_SEH
 		0x5AB1E8	??1phBoundTerrain@@QAE@XZ_SEH
 		0x5AB20B	?CreateInstance@phMaterialMgr@@SAAAV1@H@Z_SEH
 		0x5AB220	??0phMaterialMgr@@IAE@PAVphMaterial@@H@Z_SEH
 		0x5AB24F	??Hstring@@QBE?AV0@PBD@Z_SEH
 		0x5AB278	??H@YA?AVstring@@PBDABV0@@Z_SEH
 		0x5AB2A1	??Gstring@@QBE?AV0@PBD@Z_SEH
 		0x5AB2B3	??Zstring@@QAEXPBD@Z_SEH
 		0x5AB2C5	?MinusEqual@string@@QAEXD@Z_SEH
 		0x5AB2F7	?SaveName@string@@QAEXABV1@H00@Z_SEH
 		0x5AB349	?FindFile@string@@QAEHABV1@H00@Z_SEH
 		0x5AB3A3	?CommaFile@string@@QBEHXZ_SEH
 		0x5AB3CC	?FileName@string@@QBE?AV1@XZ_SEH
 		0x5AB3DE	?ExpandEnvs@string@@QAEXXZ_SEH
 		0x5AB3F8	??0asRoot@@QAE@XZ_SEH
 		0x5AB418	??1asNode@@UAE@XZ_SEH
 		0x5AB42A	?Load@asNode@@UAE_NXZ_SEH
 		0x5AB43C	?Save@asNode@@UAE_NXZ_SEH
 		0x5AB458	??0asCullManager@@QAE@HH@Z_SEH
 		0x5AB46A	??1asCullManager@@UAE@XZ_SEH
 		0x5AB488	??1asCamera@@UAE@XZ_SEH
 		0x5AB4A5	??0asCamera@@QAE@XZ_SEH
 		0x5AB4B8	??0asLinearCS@@QAE@XZ_SEH
 		0x5AB4D8	??0eqEventQ@@QAE@H@Z_SEH
 		0x5AB4EA	??1eqEventQ@@UAE@XZ_SEH
 		0x5AB50B	?AddStaticMaterial@modShader@@SAPAUgfxMaterial@@ABU2@@Z_SEH
 		0x5AB52B	?modGetStatic@@YAPAVmodStatic@@PBDP6AXAAVVector3@@PAX@Z2_N@Z_SEH
 		0x5AB54B	?CreateViewport@gfxPipeline@@SAPAVgfxViewport@@XZ_SEH
 		0x5AB56B	?CreateVertexBuffer@gfxPipeline@@SAPAUgfxVertexBuffer@@II_N@Z_SEH
 		0x5AB58B	?InitCache@gfxTexture@@SAXXZ_SEH
 		0x5AB5AB	?Clone@gfxPacket@@QBEPAV1@XZ_SEH
 		0x5AB5CB	?gfxGetTextureMovie@@YAPAVgfxTextureMovie@@AAPAVgfxTexture@@PBD_N@Z_SEH
 		0x5AB5EB	?InitFixed@HashTable@@AAEXHH@Z_SEH
 		0x5AB600	?Insert@HashTable@@QAE_NPBDPAX@Z_SEH
 		0x5AB644	??0vehCarDamage@@QAE@XZ_SEH
 		0x5AB656	??1vehCarDamage@@UAE@XZ_SEH
 		0x5AB676	?Init@vehCarDamage@@QAEXPAVvehCar@@PBD@Z_SEH
 		0x5AB7BC	??0vehCarSim@@QAE@XZ_SEH
 		0x5AB8F4	??1vehCarSim@@UAE@XZ_SEH
 		0x5AB908	??1vehCarModel@@QAE@XZ_SEH
 		0x5AB93E	?Init@vehCarModel@@QAEXPAVvehCar@@PBDH@Z_SEH
 		0x5AB95E	?InitBound@vehCarModel@@QAEXPBD_N@Z_SEH
 		0x5AB978	??0vehTransmission@@QAE@XZ_SEH
 		0x5AB9A6	?LoadEngine@aiAmbientVehicleAudio@@QAE_NPAD0@Z_SEH
 		0x5AB9C6	?LoadHorn@aiAmbientVehicleAudio@@QAE_NPAD0@Z_SEH
 		0x5AB9E6	?LoadVoices@aiAmbientVehicleAudio@@QAE_NPAD0_N@Z_SEH
 		0x5ABA06	?LoadImpacts@aiAmbientVehicleAudio@@QAE_NPAD0@Z_SEH
 		0x5ABA31	?Init@vehCarAudioContainer@@QAEXPBDPAVvehCarSim@@PAVvehCarDamage@@H@Z_SEH
 		0x5ABA51	?InitPolice@vehCarAudioContainer@@QAEXPBDPAVvehCarSim@@PAVvehCarDamage@@H@Z_SEH
 		0x5ABA7C	?InitSemi@vehCarAudioContainer@@QAEXPBDPAVvehCarSim@@PAVvehCarDamage@@H@Z_SEH
 		0x5ABAA7	?InitNitro@vehCarAudioContainer@@QAEXPBDPAVvehCarSim@@PAVvehCarDamage@@H@Z_SEH
 		0x5ABAD3	??0vehWheelPtx@@QAE@XZ_SEH
 		0x5ABAF0	??1vehWheelPtx@@UAE@XZ_SEH
 		0x5ABB05	?ConstructClass@vehWheelPtx@@SAXPBD@Z_SEH
 		0x5ABB18	??0vehWheel@@QAE@XZ_SEH
 		0x5ABB4E	??0vehPoliceCarAudio@@QAE@PAVvehCarSim@@PAVvehCarDamage@@PBD2_N@Z_SEH
 		0x5ABB60	??1vehPoliceCarAudio@@UAE@XZ_SEH
 		0x5ABB78	??0vehStuck@@QAE@XZ_SEH
 		0x5ABBA6	?Init@vehSiren@@QAE_NXZ_SEH
 		0x5ABBB8	??0vehSplash@@QAE@XZ_SEH
 		0x5ABCB2	??0vehTrailer@@QAE@XZ_SEH
 		0x5ABDA3	??1vehTrailer@@UAE@XZ_SEH
 		0x5ABDBB	?Create@vehBreakableMgr@@QAEPAVvehBreakable@@PBD0PAPAVmodStatic@@HH@Z_SEH
 		0x5ABDD8	??0vehEngine@@QAE@XZ_SEH
 		0x5ABDF8	??0vehSuspension@@QAE@XZ_SEH
 		0x5ABE18	??0vehAxle@@QAE@XZ_SEH
 		0x5ABE38	??0vehDrivetrain@@QAE@XZ_SEH
 		0x5ABE63	??0vehBound@@QAE@XZ_SEH
 		0x5ABE75	??1vehBound@@QAE@XZ_SEH
 		0x5ABE8B	??0vehHornAudio@@QAE@PAV0@@Z_SEH
 		0x5ABEA0	?AllocTiming@vehHornAudio@@QAEXXZ_SEH
 		0x5ABED4	??0vehCarAudio@@QAE@PAVvehCarSim@@PAVvehCarDamage@@PBD_N3@Z_SEH
 		0x5ABEF4	??1vehCarAudio@@UAE@XZ_SEH
 		0x5ABF14	?GetSpeed@vehCarAudio@@QAEMXZ_SEH
 		0x5ABF3E	??0vehSemiCarAudio@@QAE@PAVvehCarSim@@PAVvehCarDamage@@PAD_N3@Z_SEH
 		0x5ABF6E	??0vehNitroCarAudio@@QAE@PAVvehCarSim@@PAVvehCarDamage@@PAD_N3@Z_SEH
 		0x5ABF8B	?Load@vehEngineAudio@@QAEHPAVStream@@@Z_SEH
 		0x5ABFAB	?LoadCSV@vehSurfaceAudio@@QAE_NPAD0@Z_SEH
 		0x5ABFC8	??0UIMenu@@QAE@H@Z_SEH
 		0x5ABFDA	??1UIMenu@@UAE@XZ_SEH
 		0x5ABFEF	?AddHotSpot@UIMenu@@QAEPAVuiWidget@@HPADMMMMVdatCallback@@@Z_SEH
 		0x5AC00C	?AddTextDropdown@UIMenu@@QAEPAVUITextDropdown@@HPAULocString@@PAHMMMMVstring@@HHHVdatCallback@@PAD3@Z_SEH
 		0x5AC029	?AddTextRoller@UIMenu@@QAEPAVUITextRoller@@HPAULocString@@PAHMMMMVstring@@HHHHVdatCallback@@@Z_SEH
 		0x5AC046	?AddTextRoller2@UIMenu@@QAEPAVUITextRoller2@@HPAULocString@@PAHMMMMVstring@@HHHHVdatCallback@@@Z_SEH
 		0x5AC063	?AddTextScroll@UIMenu@@QAEPAVUITextScroll@@HPAXMMMMVstring@@HPAHVdatCallback@@@Z_SEH
 		0x5AC078	?AddCompScroll@UIMenu@@QAEPAVUICompositeScroll@@HMMMMMHPAHHHVdatCallback@@@Z_SEH
 		0x5AC08D	?AddTextField@UIMenu@@QAEPAVUITextField@@HPAULocString@@PADMMMMHHHHHVdatCallback@@@Z_SEH
 		0x5AC0A2	?AddUIControl@UIMenu@@QAEPAVUIControlWidget@@HMMMMMPAVmmIO@@VdatCallback@@@Z_SEH
 		0x5AC0B7	?AddSlider@UIMenu@@QAEPAVUISlider@@HPAULocString@@PAMMMMMMMHHHHVdatCallback@@2@Z_SEH
 		0x5AC0CC	?AddButton@UIMenu@@QAEPAVUIButton@@HPAULocString@@MMMMHHVdatCallback@@H@Z_SEH
 		0x5AC0E1	?AddLabel@UIMenu@@QAEPAVUILabel@@HPAULocString@@MMMMHH@Z_SEH
 		0x5AC0F6	?AddBMLabel@UIMenu@@QAEPAVUIBMLabel@@HPADPAVstring@@MMPAH@Z_SEH
 		0x5AC10B	?AddIcon@UIMenu@@QAEPAVUIIcon@@HPADMM@Z_SEH
 		0x5AC120	?AddIconW@UIMenu@@QAEPAVUIIconW@@HPAULocString@@PADMMMMVdatCallback@@@Z_SEH
 		0x5AC135	?AddToggle@UIMenu@@QAEPAVUIToggleButton@@HPAULocString@@PAHMMMMHHVdatCallback@@@Z_SEH
 		0x5AC14A	?AddToggle2@UIMenu@@QAEPAVUIToggleButton2@@HPAULocString@@PAHMMMMHHVdatCallback@@@Z_SEH
 		0x5AC15F	?AddMex@UIMenu@@QAEPAVUIMexButton@@HPAULocString@@PAHHMMMMHHVdatCallback@@@Z_SEH
 		0x5AC174	?AddBMButton@UIMenu@@QAEPAVUIBMButton@@HPADMMHVdatCallback@@PAHHH1@Z_SEH
 		0x5AC189	?AddCWArray@UIMenu@@QAEPAVUICWArray@@HMMMMHVdatCallback@@@Z_SEH
 		0x5AC19E	?AddVScrollBar@UIMenu@@QAEPAVUIVScrollBar@@HPAHMMMMMMHHVdatCallback@@@Z_SEH
 		0x5AC280	??0MenuManager@@QAE@XZ_SEH
 		0x5AC34F	??1MenuManager@@UAE@XZ_SEH
 		0x5AC37A	?Init@MenuManager@@QAEXHHPAD@Z_SEH
 		0x5AC38F	?Init@MenuManager@@QAEXPAVasCamera@@HHMMMM@Z_SEH
 		0x5AC3F1	?InitCommonStuff@MenuManager@@QAEXHH@Z_SEH
 		0x5AC406	?AllocateMenuSwitchAudio@MenuManager@@QAEXXZ_SEH
 		0x5AC426	?AddBrackets@MenuManager@@QAEXPAVUIIcon@@0PAVuiWidget@@MM@Z_SEH
 		0x5AC438	??0uiNavBar@@QAE@H@Z_SEH
 		0x5AC46E	??0UITextField@@QAE@XZ_SEH
 		0x5AC480	??1UITextField@@UAE@XZ_SEH
 		0x5AC495	?Init@UITextField@@QAEXPAULocString@@PADMMMMHHHHHVdatCallback@@PAVUIMenu@@@Z_SEH
 		0x5AC4B3	??0UITextDropdown@@QAE@XZ_SEH
 		0x5AC4C5	??1UITextDropdown@@UAE@XZ_SEH
 		0x5AC500	?Init@UITextDropdown@@QAEXPAULocString@@PAHMMMMVstring@@HHHVdatCallback@@PAD3@Z_SEH
 		0x5AC512	?AssignString@UITextDropdown@@QAEXVstring@@@Z_SEH
 		0x5AC54C	??0UITextRoller@@QAE@XZ_SEH
 		0x5AC56C	??1UITextRoller@@UAE@XZ_SEH
 		0x5AC589	?Init@UITextRoller@@QAEXPAULocString@@PAHMMMMVstring@@HHHHVdatCallback@@PAVUIMenu@@@Z_SEH
 		0x5AC59B	?SetString@UITextRoller@@QAEXVstring@@@Z_SEH
 		0x5AC5D1	??0UITextRoller2@@QAE@XZ_SEH
 		0x5AC5F1	??1UITextRoller2@@UAE@XZ_SEH
 		0x5AC619	?Init@UITextRoller2@@QAEXPAULocString@@PAHMMMMVstring@@HHHHVdatCallback@@PAVUIMenu@@@Z_SEH
 		0x5AC62B	?SetString@UITextRoller2@@QAEXVstring@@@Z_SEH
 		0x5AC669	??0UITextScroll@@QAE@XZ_SEH
 		0x5AC686	??1UITextScroll@@UAE@XZ_SEH
 		0x5AC6A3	?Init@UITextScroll@@QAEXPAXMMMMVstring@@HPAHVdatCallback@@@Z_SEH
 		0x5AC6C0	?Recalc@UITextScroll@@QAEXVstring@@@Z_SEH
 		0x5AC6DA	?InitTextScroll@UITextScroll@@AAEXVstring@@@Z_SEH
 		0x5AC70E	??0UICompositeScroll@@QAE@XZ_SEH
 		0x5AC720	??1UICompositeScroll@@UAE@XZ_SEH
 		0x5AC774	??0UIControlWidget@@QAE@XZ_SEH
 		0x5AC786	??1UIControlWidget@@UAE@XZ_SEH
 		0x5AC7A3	??0UISlider@@QAE@XZ_SEH
 		0x5AC7B5	??1UISlider@@UAE@XZ_SEH
 		0x5AC7CA	?Init@UISlider@@QAEXPAULocString@@PAMMMMMMMHHHHVdatCallback@@PAVUIMenu@@2@Z_SEH
 		0x5AC7F3	??0UIButton@@QAE@XZ_SEH
 		0x5AC805	??1UIButton@@UAE@XZ_SEH
 		0x5AC823	??0UILabel@@QAE@XZ_SEH
 		0x5AC835	??1UILabel@@UAE@XZ_SEH
 		0x5AC848	??0UIBMLabel@@QAE@XZ_SEH
 		0x5AC868	??1UIBMLabel@@UAE@XZ_SEH
 		0x5AC87A	?LoadBitmap@UIBMLabel@@AAEXXZ_SEH
 		0x5AC898	??0UIIcon@@QAE@XZ_SEH
 		0x5AC8CE	??0UIIconW@@QAE@XZ_SEH
 		0x5AC8E0	??1UIIconW@@UAE@XZ_SEH
 		0x5AC903	??0UIToggleButton@@QAE@XZ_SEH
 		0x5AC915	??1UIToggleButton@@UAE@XZ_SEH
 		0x5AC933	??0UIToggleButton2@@QAE@XZ_SEH
 		0x5AC953	??0UIMexButton@@QAE@XZ_SEH
 		0x5AC968	??0UIBMButton@@QAE@XZ_SEH
 		0x5AC97A	??1UIBMButton@@UAE@XZ_SEH
 		0x5AC98F	?Init@UIBMButton@@QAEXPADMMHHPAHHHPAULocString@@VdatCallback@@3@Z_SEH
 		0x5AC9A4	?AllocateSounds@UIBMButton@@CAXXZ_SEH
 		0x5AC9CE	??0UICWArray@@QAE@XZ_SEH
 		0x5AC9E0	??1UICWArray@@UAE@XZ_SEH
 		0x5ACA08	??0UIVScrollBar@@QAE@XZ_SEH
 		0x5ACA1A	??1UIVScrollBar@@UAE@XZ_SEH
 		0x5ACA38	??0sfPointer@@QAE@XZ_SEH
 		0x5ACA4A	??1sfPointer@@UAE@XZ_SEH
 		0x5ACA73	??0mmToolTip@@QAE@XZ_SEH
 		0x5ACA85	??1mmToolTip@@UAE@XZ_SEH
 		0x5ACAAE	??0TextDropWidget@@QAE@XZ_SEH
 		0x5ACAC0	??1TextDropWidget@@UAE@XZ_SEH
 		0x5ACAD2	?Init@TextDropWidget@@QAEXPAXMMMMMVstring@@H@Z_SEH
 		0x5ACAE4	?SetString@TextDropWidget@@QAEXVstring@@@Z_SEH
 		0x5ACAF8	??0mmDropDown@@QAE@XZ_SEH
 		0x5ACB15	??1mmDropDown@@UAE@XZ_SEH
 		0x5ACB27	?Init@mmDropDown@@QAEXPAXMMMMVstring@@H@Z_SEH
 		0x5ACB44	?InitString@mmDropDown@@QAEXVstring@@@Z_SEH
 		0x5ACB56	?SetString@mmDropDown@@AAEXVstring@@@Z_SEH
 		0x5ACB68	??0VSWidget@@QAE@XZ_SEH
 		0x5ACB7A	??1VSWidget@@UAE@XZ_SEH
 		0x5ACB98	??0mmSlider@@QAE@XZ_SEH
 		0x5ACBAA	??1mmSlider@@UAE@XZ_SEH
 		0x5ACBC8	??1mmToggle@@UAE@XZ_SEH
 		0x5ACBE8	??1mmToggle2@@UAE@XZ_SEH
 		0x5ACC26	??0GraphicsOptions@@QAE@H@Z_SEH
 		0x5ACC40	SEH_4F4B60
 		0x5ACC52	?SetupResChoices@@YAXXZ_SEH
 		0x5ACC64	SEH_4F4F30
 		0x5ACC76	??1GraphicsOptions@@UAE@XZ_SEH
 		0x5ACCAF	??0VehicleSelectBase@@QAE@H@Z_SEH
 		0x5ACCC1	?IncColor@VehicleSelectBase@@QAEXXZ_SEH
 		0x5ACCD3	?DecColor@VehicleSelectBase@@QAEXXZ_SEH
 		0x5ACD31	?InitCarSelection@VehicleSelectBase@@QAEXHMMMM@Z_SEH
 		0x5ACD5F	??1VehicleSelectBase@@UAE@XZ_SEH
 		0x5ACD71	?SetPick@VehicleSelectBase@@QAEXHF@Z_SEH
 		0x5ACDB4	??0AudioOptions@@QAE@H@Z_SEH
 		0x5ACDE2	??1AudioOptions@@UAE@XZ_SEH
 		0x5ACDF7	?ToggleMusic@AudioOptions@@QAEXXZ_SEH
 		0x5ACE26	??0Dialog_Eject@@QAE@HMMMMPAD@Z_SEH
 		0x5ACE46	??1Dialog_Eject@@UAE@XZ_SEH
 		0x5ACE71	??0Dialog_City2@@QAE@HMMMMPAD@Z_SEH
 		0x5ACE91	??1Dialog_City2@@UAE@XZ_SEH
 		0x5ACEA8	??0Dialog_ReplayEdit@@QAE@HMMMMPAD@Z_SEH
 		0x5ACEF7	??0Dialog_Replay@@QAE@HMMMMPAD@Z_SEH
 		0x5ACF17	??1Dialog_Replay@@UAE@XZ_SEH
 		0x5ACF29	?GetDescription@Dialog_Replay@@QAEPADXZ_SEH
 		0x5ACF48	??0Dialog_Host@@QAE@HMMMMPAD@Z_SEH
 		0x5ACF68	??0Dialog_Password@@QAE@HMMMMPAD@Z_SEH
 		0x5ACF88	??0Dialog_RaceEnvironment@@QAE@HMMMMPAD@Z_SEH
 		0x5ACF9A	??1Dialog_RaceEnvironment@@UAE@XZ_SEH
 		0x5ACFC3	??0Dialog_HallOfFame@@QAE@HMMMMPAD@Z_SEH
 		0x5ACFD5	??1Dialog_HallOfFame@@UAE@XZ_SEH
 		0x5ACFF5	?AddRaceRecord@Dialog_HallOfFame@@QAEXHPAD00H00@Z_SEH
 		0x5AD00A	?InitRaceRecord@Dialog_HallOfFame@@QAEXXZ_SEH
 		0x5AD03E	??0Dialog_DriverRec@@QAE@HMMMMPAD@Z_SEH
 		0x5AD050	??1Dialog_DriverRec@@UAE@XZ_SEH
 		0x5AD070	?AddDriverRecord@Dialog_DriverRec@@QAEHHPADHM0H@Z_SEH
 		0x5AD088	??0Dialog_Message@@QAE@HMMMMPAD@Z_SEH
 		0x5AD0B0	??0Dialog_NewPlayer@@QAE@HMMMMPAD@Z_SEH
 		0x5AD0D6	??0Dialog_Serial@@QAE@HMMMMPAD@Z_SEH
 		0x5AD0E8	??1Dialog_Serial@@UAE@XZ_SEH
 		0x5AD108	??0Dialog_ControlAssign@@QAE@HMMMMPAD@Z_SEH
 		0x5AD128	??0Dialog_TCPIP@@QAE@HMMMMPAD@Z_SEH
 		0x5AD198	??0NetArena@@QAE@H@Z_SEH
 		0x5AD1B8	??1NetArena@@UAE@XZ_SEH
 		0x5AD1CD	?AddRosterName@NetArena@@QAEXPAULocString@@00KHH@Z_SEH
 		0x5AD1DF	?GetRaceName@NetArena@@QAEPADXZ_SEH
 		0x5AD222	??0HostRaceMenu@@QAE@H@Z_SEH
 		0x5AD25E	??1HostRaceMenu@@UAE@XZ_SEH
 		0x5AD27B	?InitCRWidgets@HostRaceMenu@@UAEXXZ_SEH
 		0x5AD2B9	??0ControlSetup@@QAE@H@Z_SEH
 		0x5AD2F4	??1ControlSetup@@UAE@XZ_SEH
 		0x5AD306	?CreateDeviceOptions@ControlSetup@@QAEXXZ_SEH
 		0x5AD318	??0ControlCustom@@QAE@H@Z_SEH
 		0x5AD340	??0OptionsMenu@@QAE@H@Z_SEH
 		0x5AD358	??0CrashCourseIntro@@QAE@H@Z_SEH
 		0x5AD378	??1ccStatus@@UAE@XZ_SEH
 		0x5AD3B8	??0CrashCourse@@QAE@H@Z_SEH
 		0x5AD3F0	??1CrashCourse@@UAE@XZ_SEH
 		0x5AD402	?PreSetup@CrashCourse@@UAEXXZ_SEH
 		0x5AD44F	??0NetSelectMenu@@QAE@H@Z_SEH
 		0x5AD47D	??1NetSelectMenu@@UAE@XZ_SEH
 		0x5AD498	??0RaceMenu@@QAE@H@Z_SEH
 		0x5AD4C6	??0VehShowcase@@QAE@H@Z_SEH
 		0x5AD4D8	??1VehShowcase@@UAE@XZ_SEH
 		0x5AD4EA	?PreSetup@VehShowcase@@UAEXXZ_SEH
 		0x5AD508	??0Vehicle@@QAE@H@Z_SEH
 		0x5AD528	??0AboutMenu@@QAE@H@Z_SEH
 		0x5AD56C	??0MainMenu@@QAE@H@Z_SEH
 		0x5AD59A	??1MainMenu@@UAE@XZ_SEH
 		0x5AD5AF	?InitDriver@MainMenu@@QAEXXZ_SEH
 		0x5AD5C8	??0RaceMenuBase@@QAE@H@Z_SEH
 		0x5AD623	?Init@RaceMenuBase@@QAEXH@Z_SEH
 		0x5AD635	??1RaceMenuBase@@UAE@XZ_SEH
 		0x5AD648	??0PUResults@@QAE@HMMMMPADHH@Z_SEH
 		0x5AD67E	?Init320@PUResults@@QAEXXZ_SEH
 		0x5AD6B4	?Init640@PUResults@@QAEXXZ_SEH
 		0x5AD6D8	??0PUGraphics@@QAE@HMMMM@Z_SEH
 		0x5AD6F8	??0PUMain@@QAE@HMMMMPAD@Z_SEH
 		0x5AD718	??0PURoster@@QAE@HMMMM@Z_SEH
 		0x5AD738	??0PUQuit@@QAE@HMMMMPAD@Z_SEH
 		0x5AD758	??0PUReplay@@QAE@HMMMMPAD@Z_SEH
 		0x5AD778	??0PUKey@@QAE@HMMMM@Z_SEH
 		0x5AD78D	?PreSetup@PUKey@@EAEXXZ_SEH
 		0x5AD7A8	??0PUReplaySave@@QAE@HMMMMPAD@Z_SEH
 		0x5AD7C8	??0PUChat@@QAE@HMMMMPAD@Z_SEH
 		0x5AD7FE	??0PUControl@@QAE@HMMMM@Z_SEH
 		0x5AD810	??1PUControl@@UAE@XZ_SEH
 		0x5AD828	??0PUDebug@@QAE@HMMMM@Z_SEH
 		0x5AD848	??0PUOptions@@QAE@HMMMM@Z_SEH
 		0x5AD873	??0PUAudioOptions@@QAE@HMMMM@Z_SEH
 		0x5AD888	??0PUExit@@QAE@HMMMMPAD@Z_SEH
 		0x5AD8A8	??0PUMenuBase@@QAE@HMMMMPAD_N@Z_SEH
 		0x5AD8BA	??1PUMenuBase@@UAE@XZ_SEH
 		0x5AD8E6	??0OptionsBase@@QAE@H@Z_SEH
 		0x5AD906	??1OptionsBase@@UAE@XZ_SEH
 		0x5AD918	??0AudSoundBase@@QAE@PAV0@@Z_SEH
 		0x5AD92A	??0AudSoundBase@@QAE@IHF@Z_SEH
 		0x5AD93C	??1AudSoundBase@@UAE@XZ_SEH
 		0x5AD94E	??0AudStream@@QAE@IHF@Z_SEH
 		0x5AD960	??0AudMidi@@QAE@AAVAudManagerBase@@@Z_SEH
 		0x5AD972	??1AudMidi@@UAE@XZ_SEH
 		0x5AD984	??1AudStreamingMusic@@UAE@XZ_SEH
 		0x5AD998	??1AudManagerBase@@UAE@XZ_SEH
 		0x5AD9AD	?RestartAudio@AudManagerBase@@QAEXHHH@Z_SEH
 		0x5AD9C8	??0Aud3DObjectManager@@QAE@H@Z_SEH
 		0x5AD9DA	??1Aud3DObjectManager@@UAE@XZ_SEH
 		0x5AD9EF	?InitAmbObjContainer@Aud3DObjectManager@@QAEXPAD@Z_SEH
 		0x5ADA04	?AllocateSample@Aud3DObjectManager@@QAEHPADK@Z_SEH
 		0x5ADA19	?AllocateSample@Aud3DObjectManager@@QAEHPADHK@Z_SEH
 		0x5ADA3B	??0AudSpeech@@QAE@_N@Z_SEH
 		0x5ADA50	?AllocateSpeechData@AudSpeech@@QAEXPADMM@Z_SEH
 		0x5ADA76	?LoadVoices@AudCreatureContainer@@QAE_NPAD0@Z_SEH
 		0x5ADA8B	??0AudImpact@@QAE@PAV0@@Z_SEH
 		0x5ADAA0	?ReadCSV@AudImpact@@AAEHPAVStream@@@Z_SEH
 		0x5ADAC6	??0AudCreature@@QAE@PAV0@@Z_SEH
 		0x5ADAFC	?ReadCSV@AudCreature@@AAEHPAVStream@@@Z_SEH
 		0x5ADB1B	?CreateAmbientObject@Aud3DAmbObjContainer@@AAEXPAD@Z_SEH
 		0x5ADB46	??0Aud3DSampleWrapper@@QAE@PADHK@Z_SEH
 		0x5ADB5B	??0Aud3DSampleWrapper@@QAE@HHK@Z_SEH
 		0x5ADB7B	?LoadOneShots@AudSpeechData@@AAEXPAD0@Z_SEH
 		0x5ADB98	??1Aud3DAmbientObject@@UAE@XZ_SEH
 		0x5ADBBB	??0DMusicObject@@QAE@H@Z_SEH
 		0x5ADBD0	?InitLoader@DMusicObject@@AAEHXZ_SEH
 		0x5ADBE5	?InitPort@DMusicObject@@AAEHPAUIDirectSound@@KHKK@Z_SEH
 		0x5ADBFA	?AllocateMotifs@DMusicObject@@QAEXH@Z_SEH
 		0x5ADC1B	?Init@DMusicManager@@QAEHPAUIDirectSound@@HKHKK@Z_SEH
 		0x5ADC3B	?LoadFromFile@CLoader@@AAEJPAU_DMUS_OBJECTDESC@@PAPAUIDirectMusicObject@@@Z_SEH
 		0x5ADC50	?LoadFromMemory@CLoader@@AAEJPAU_DMUS_OBJECTDESC@@PAPAUIDirectMusicObject@@@Z_SEH
 		0x5ADC68	??1AudManager@@UAE@XZ_SEH
 		0x5ADC7D	?Init@AudManager@@QAEXHHHPADFF@Z_SEH
 		0x5ADC92	?InitSpeech@AudManager@@QAEXHHPAD@Z_SEH
 		0x5ADCA8	??1MMDMusicManager@@QAE@XZ_SEH
 		0x5ADCBD	?EchoOn@MMDMusicManager@@QAEXMM@Z_SEH
 		0x5ADCDB	?InitCNR@mmSpeechContainer@@AAEXPAD@Z_SEH
 		0x5ADCF0	?InitRace@mmSpeechContainer@@AAEXHHPAD@Z_SEH
 		0x5ADD05	?InitCC@mmSpeechContainer@@AAEXHPAD@Z_SEH
 		0x5ADD18	??1mmCCSpeech@@UAE@XZ_SEH
 		0x5ADD3B	?Init@mmDirSnd@@SAPAV1@KEHHPADFF@Z_SEH
 		0x5ADD66	??0camTrackCS@@QAE@XZ_SEH
 		0x5ADD78	??1camTrackCS@@UAE@XZ_SEH
 		0x5ADDA3	??0camViewCS@@QAE@XZ_SEH
 		0x5ADDB8	?Instance@camViewCS@@SAPAV1@AAVvehCar@@@Z_SEH
 		0x5ADDD8	??0camPointCS@@QAE@XZ_SEH
 		0x5ADDF8	??0camTransitionCS@@QAE@XZ_SEH
 		0x5ADE18	??0camBaseCS@@QAE@XZ_SEH
 		0x5ADE38	??1mmStatePack@@QAE@XZ_SEH
 		0x5ADE58	??0mmStatePack@@QAE@XZ_SEH
 		0x5ADE78	??1mmPlayerData@@UAE@XZ_SEH
 		0x5ADE9B	?Init@mmRewardList@@QAEXH@Z_SEH
 		0x5ADEAD	?UnlockPlayerRewards@mmRewardList@@SAXPAD@Z_SEH
 		0x5ADEBF	?CheckReward@mmRewardList@@SA_NPADHPAVmmRewardRecord@@@Z_SEH
 		0x5ADEDB	?Load@mmCityList@@QAEXPAD@Z_SEH
 		0x5ADEFB	?Load@mmVehList@@QAEXPAD@Z_SEH
 		0x5ADF18	??0mmMiscData@@QAE@XZ_SEH
 		0x5ADF2A	??1mmMiscData@@UAE@XZ_SEH
 		0x5ADF4A	?Init@mmMiscData@@QAEHPADHHH@Z_SEH
 		0x5ADF86	?NewRecord@mmMiscData@@QAEHHPADMH0HH@Z_SEH
 		0x5ADFA6	??0mmPlayerConfig@@QAE@XZ_SEH
 		0x5ADFB8	??1mmPlayerConfig@@UAE@XZ_SEH
 		0x5ADFD8	??1mmPlayerDirectory@@UAE@XZ_SEH
 		0x5ADFF8	??0mmPlayerData@@QAE@XZ_SEH
 		0x5AE00D	?GetPassedMask@mmPlayerData@@QAEHPADH@Z_SEH
 		0x5AE022	?GetNumPassed@mmPlayerData@@QAEHPADH@Z_SEH
 		0x5AE037	?GetTotalPassed@mmPlayerData@@QAEHPAD@Z_SEH
 		0x5AE057	?GetScore@mmPlayerData@@QAEHPADH@Z_SEH
 		0x5AE077	?GetTotalScore@mmPlayerData@@QAEHPAD@Z_SEH
 		0x5AE08C	?ResolveCheckpointProgress@mmPlayerData@@QAEHPAD@Z_SEH
 		0x5AE0A1	?ResolveCrashProgress@mmPlayerData@@QAEHPAD@Z_SEH
 		0x5AE0B3	?RegisterFinish@mmPlayerData@@QAEHVmmPlayerRecord@@HH@Z_SEH
 		0x5AE0C8	?Load@mmInfoBase@@QAEHPAD@Z_SEH
 		0x5AE0DA	?Save@mmInfoBase@@QAEHPAD@Z_SEH
 		0x5AE0FB	?InitCityRecord@mmPlayerCityRecord@@QAEXPADMHHHH@Z_SEH
 		0x5AE123	?NewRecord@mmPlayerCityRecord@@QAEHVmmPlayerRecord@@HH@Z_SEH
 		0x5AE13B	?Register@mmPositions@@QAEHAAVVector4@@HHHHPAD@Z_SEH
 		0x5AE168	?Load@mmCityInfo@@QAEHPAD@Z_SEH
 		0x5AE188	??0mmInput@@QAE@XZ_SEH
 		0x5AE19A	??1mmInput@@UAE@XZ_SEH
 		0x5AE1D0	?AttachToPipe@mmInput@@QAEHXZ_SEH
 		0x5AE1EB	?Init@mmJoyMan@@QAEHPAUHINSTANCE__@@PAUHWND__@@@Z_SEH
 		0x5AE262	??1mmJoystick@@QAE@XZ_SEH
 		0x5AE298	?InputCreateEffect@mmJoystick@@QAEXXZ_SEH
 		0x5AE2C3	??1mmTextNode@@UAE@XZ_SEH
 		0x5AE2D8	??0asMeshSetForm@@QAE@XZ_SEH
 		0x5AE2EA	?SetShape@asMeshSetForm@@QAEXPAD0_NPAVVector3@@@Z_SEH
 		0x5AE313	??0mmVehicleForm@@QAE@XZ_SEH
 		0x5AE330	??1mmVehicleForm@@UAE@XZ_SEH
 		0x5AE342	?SetShape@mmVehicleForm@@QAEXPAD00PAVVector3@@@Z_SEH
 		0x5AE358	??0aiMap@@QAE@XZ_SEH
 		0x5AE36A	??1aiMap@@UAE@XZ_SEH
 		0x5AE3F8	?Init@aiMap@@QAEXPAD00ABUdgStatePack@@HPAPAVvehCar@@_N@Z_SEH
 		0x5AE42E	?ReadBinary@aiMap@@QAEXPAD0@Z_SEH
 		0x5AE453	??0aiTrafficLightSet@@QAE@PAVaiIntersection@@@Z_SEH
 		0x5AE473	??0aiCableCar@@QAE@XZ_SEH
 		0x5AE490	??1aiCableCar@@QAE@XZ_SEH
 		0x5AE4AD	?Init@aiCableCar@@QAEXPADHHF@Z_SEH
 		0x5AE4C8	??0aiSubway@@QAE@XZ_SEH
 		0x5AE4E8	??1aiSubway@@QAE@XZ_SEH
 		0x5AE505	?Init@aiSubway@@QAEXPADHHHHHPAV1@1@Z_SEH
 		0x5AE51B	?AddBangersToObsMap@aiPath@@QAEXXZ_SEH
 		0x5AE53B	?Init@aiIntersection@@QAEXXZ_SEH
 		0x5AE550	?ReadBinary@aiIntersection@@QAEXPAVStream@@@Z_SEH
 		0x5AE565	?AddBangersToObsMap@aiIntersection@@QAEXXZ_SEH
 		0x5AE57E	??0aiPedestrian@@QAE@XZ_SEH
 		0x5AE593	?Init@aiPedestrian@@QAEXPADHH@Z_SEH
 		0x5AE5CC	?Init@aiVehicleAmbient@@QAEXPADH@Z_SEH
 		0x5AE5F3	??0aiVehicleInstance@@QAE@PAVaiVehicleSpline@@PAD@Z_SEH
 		0x5AE608	?InitBreakable@aiVehicleInstance@@AAE_NPBD0H@Z_SEH
 		0x5AE6AB	??0aiVehicleActive@@QAE@XZ_SEH
 		0x5AE73B	??1aiVehicleActive@@UAE@XZ_SEH
 		0x5AE781	??0aiVehicleManager@@QAE@XZ_SEH
 		0x5AE7C7	??1aiVehicleManager@@UAE@XZ_SEH
 		0x5AE7DC	?Init@aiVehicleManager@@QAEXPAD@Z_SEH
 		0x5AE7F1	?AddVehicleDataEntry@aiVehicleManager@@QAEHPAD@Z_SEH
 		0x5AE808	??0aiCTFRacer@@QAE@XZ_SEH
 		0x5AE81A	??1aiCTFRacer@@UAE@XZ_SEH
 		0x5AE83B	??0aiRaceData@@QAE@PAD0PBUdgStatePack@@@Z_SEH
 		0x5AE84D	??1aiRaceData@@UAE@XZ_SEH
 		0x5AE868	??0aiCityData@@QAE@PAD0@Z_SEH
 		0x5AE87A	??1aiCityData@@UAE@XZ_SEH
 		0x5AE8B1	??0aiVehiclePhysics@@QAE@XZ_SEH
 		0x5AE8CE	??1aiVehiclePhysics@@QAE@XZ_SEH
 		0x5AE901	??0aiVehicleSpline@@QAE@XZ_SEH
 		0x5AE92C	??1aiVehicleSpline@@QAE@XZ_SEH
 		0x5AE941	?Init@aiVehicleSpline@@QAEXPADH@Z_SEH
 		0x5AE958	??0aiGoalRandomDrive@@QAE@PAVaiRailSet@@PAVaiVehicleSpline@@@Z_SEH
 		0x5AE978	??0aiStuck@@QAE@XZ_SEH
 		0x5AE99B	??1asNetwork@@QAE@XZ_SEH
 		0x5AE9BB	?zipAutoInit@@YAXXZ_SEH
 		0x5AE9D0	?zipMultiAutoInit@@YAXPBD@Z_SEH
 		0x5AE9F6	??0gizBridge@@QAE@XZ_SEH
 		0x5AEA08	??1gizBridge@@QAE@XZ_SEH
 		0x5AEA1A	??0gizBridgeMgr@@QAE@XZ_SEH
 		0x5AEA2C	??1gizBridgeMgr@@UAE@XZ_SEH
 		0x5AEA4C	?Init@gizBridgeMgr@@QAE_NPAD00@Z_SEH
 		0x5AEA68	??0gizSailboat@@QAE@XZ_SEH
 		0x5AEA7A	??1gizSailboat@@QAE@XZ_SEH
 		0x5AEA8F	?Init@gizSailboat@@QAEXPADPAVdgPath@@@Z_SEH
 		0x5AEAA1	??0gizSailboatMgr@@QAE@XZ_SEH
 		0x5AEAB3	??1gizSailboatMgr@@UAE@XZ_SEH
 		0x5AEAD3	?Init@gizSailboatMgr@@QAE_NPAD00@Z_SEH
 		0x5AEAE8	??1gizTrainCar@@QAE@XZ_SEH
 		0x5AEAFD	?Init@gizTrainCar@@QAEXPADPAVdgPath@@M@Z_SEH
 		0x5AEB2B	??0gizTrain@@QAE@XZ_SEH
 		0x5AEB4B	??1gizTrain@@QAE@XZ_SEH
 		0x5AEB5D	??0gizTrainMgr@@QAE@XZ_SEH
 		0x5AEB6F	??1gizTrainMgr@@UAE@XZ_SEH
 		0x5AEB8F	?Init@gizTrainMgr@@QAE_NPAD00@Z_SEH
 		0x5AEBB3	??0gizFerry@@QAE@XZ_SEH
 		0x5AEBD0	??1gizFerry@@QAE@XZ_SEH
 		0x5AEBE5	?Init@gizFerry@@QAEXPADPAVdgPath@@@Z_SEH
 		0x5AEBF7	??0gizFerryMgr@@QAE@XZ_SEH
 		0x5AEC09	??1gizFerryMgr@@UAE@XZ_SEH
 		0x5AEC29	?Init@gizFerryMgr@@QAE_NPAD00@Z_SEH
 		0x5AEC48	??0gizParkedCarMgr@@QAE@XZ_SEH
 		0x5AEC5A	??1gizParkedCarMgr@@UAE@XZ_SEH
 		0x5AEC6F	?Init@gizParkedCarMgr@@QAE_NPAD00@Z_SEH
 		0x5AEC88	??0gizInstance@@QAE@XZ_SEH
 		0x5AECB6	SEH_57ADE0
 		0x5AECC8	??0pedRagdollMgr@@QAE@XZ_SEH
 		0x5AECDA	??1pedRagdollMgr@@UAE@XZ_SEH
 		0x5AED05	?Init@pedRagdollMgr@@QAEXHPAPAD@Z_SEH
 		0x5AED4F	??0pedActive@@QAE@XZ_SEH
 		0x5AED7A	?Init@pedActiveData@@QAEXPBD@Z_SEH
 		0x5AED9A	??1pedActive@@UAE@XZ_SEH
 		0x5AEDBB	??0crSkeleton@@QAE@XZ_SEH
 		0x5AEDDB	?Load@crSkeletonData@@QAE_NPBD@Z_SEH
 		0x5AEE03	??0crAnimation@@QAE@HH@Z_SEH
 		0x5AEE15	??1crAnimation@@UAE@XZ_SEH
 		0x5AEE35	?InitHashTables@crAnimation@@SAXXZ_SEH
 		0x5AEE4A	?GetAnimation@crAnimation@@SAPAV1@PBD_N1PAVcrAnimFrame@@1@Z_SEH
 		0x5AEE5F	?GetChanAnimation@crAnimation@@SAPAV1@PBD_N@Z_SEH
 		0x5AEE74	?LoadAnim@crAnimation@@AAE_NPBD_N@Z_SEH
 		0x5AEE89	?LoadChanAnim@crAnimation@@AAE_NPBD@Z_SEH
 		0x5AEE9E	?CopyAnim@crAnimation@@QAEXPAV1@HH@Z_SEH
 		0x5AEEE4	??0crKinematics@@QAE@XZ_SEH
 		0x5AEEF6	??1crKinematics@@UAE@XZ_SEH
 		0x5AEF34	??0crBodyData@@QAE@AAVcrSkeletonData@@@Z_SEH
 		0x5AEF46	??1crBodyData@@UAE@XZ_SEH
 		0x5AEF58	??1asFileIO@@UAE@XZ_SEH
 		0x5AEF6A	?Save@asFileIO@@MAE_NXZ_SEH
 		0x5AEF7C	?Load@asFileIO@@MAE_NXZ_SEH
 		0x5AEFB1	?LoadAscii@modModel@@AAE_NAAVdatTokenizer@@@Z_SEH
 		0x5AEFD1	?LoadBinary@modModel@@AAE_NAAVdatBinTokenizer@@@Z_SEH
 		0x5AEFE6	?SaveToAscii@modModel@@AAE_NAAVdatBinTokenizer@@PAVStream@@@Z_SEH
 		0x5AEFF8	??0aiCableCarAudio@@QAE@XZ_SEH
 		0x5AF00A	??1aiCableCarAudio@@UAE@XZ_SEH
 		0x5AF028	??0vehWheelCheap@@QAE@XZ_SEH
 		0x5AF048	??1mmCompCity@@UAE@XZ_SEH
 		0x5AF068	??1mmCompReplay@@UAE@XZ_SEH
 		0x5AF088	??1mmCompRaceRecord@@UAE@XZ_SEH
 		0x5AF0A8	??1mmCompDRecord@@UAE@XZ_SEH
 		0x5AF0C8	??0mmCompRoster@@QAE@XZ_SEH
 		0x5AF0DA	??1mmCompRoster@@UAE@XZ_SEH
 		0x5AF0F8	??1EchoEffect@@QAE@XZ_SEH
 		0x5AF11B	?EnablePCEcho@audFX@@QAEPAVEchoEffect@@KH@Z_SEH
 		0x5AF13B	?Init@DirSnd@@SAPAV1@KE_NPAD@Z_SEH
 		0x5AF158	??1mmCNRSpeech@@QAE@XZ_SEH
 		0x5AF186	??0dgRagdoll@@QAE@XZ_SEH
 		0x5AF19B	??0dgRagdollData@@QAE@XZ_SEH
 		0x5B0670	const mmGameManager::`vftable'
 		0x5B06BC	const mmPlayer::`vftable'
 		0x5B074C	const mmReplayManager::`vftable'
 		0x5B07B8	const mmInterface::`vftable'
 		0x5B0808	const mmGame::`vftable'
 		0x5B08A4	const mmSingleStunt::`vftable'
 		0x5B0918	const mmSingleRaceMusicData::`vftable'
 		0x5B091C	const mmGameMusicData::`vftable'
 		0x5B0934	const mmPlayerRecord::`vftable'
 		0x5B093C	const mmInfoBase::`vftable'
 		0x5B0944	const Base::`vftable'
 		0x5B0954	const mmSingleBlitz::`vftable'
 		0x5B09D4	const mmSingleCircuit::`vftable'
 		0x5B0A54	const mmSingleRace::`vftable'
 		0x5B0AD4	const mmSingleRoam::`vftable'
 		0x5B0B48	const mmSingleRoamMusicData::`vftable'
 		0x5B0B58	const mmMultiBlitz::`vftable'
 		0x5B0BF4	const mmMultiCircuit::`vftable'
 		0x5B0C88	const mmMultiCR::`vftable'
 		0x5B0D28	const mmMultiRoam::`vftable'
 		0x5B0DB8	const mmMultiRace::`vftable'
 		0x5B0E4C	const mmPopup::`vftable'
 		0x5B0E84	const mmMirror::`vftable'
 		0x5B0EB8	const vehCar::`vftable'
 		0x5B0EE0	const dgPhysEntity::`vftable'
 		0x5B0F28	const mmHUD::`vftable'
 		0x5B0F80	const mmTimer::`vftable'
 		0x5B0FB4	const mmArrow::`vftable'
 		0x5B1008	const mmHudMap::`vftable'
 		0x5B1040	const mmCarRoadFF::`vftable'
 		0x5B1080	const mmDashView::`vftable'
 		0x5B10B8	const mmExternalView::`vftable'
 		0x5B10F0	const mmViewMgr::`vftable'
 		0x5B1124	const mmIcons::`vftable'
 		0x5B1174	const mmCDPlayer::`vftable'
 		0x5B11B8	const mmGameSingle::`vftable'
 		0x5B123C	const mmWaypoints::`vftable'
 		0x5B127C	const mmWPHUD::`vftable'
 		0x5B12B4	const mmGameHUD::`vftable'
 		0x5B12EC	const mmCircuitHUD::`vftable'
 		0x5B1328	const mmCRHUD::`vftable'
 		0x5B136C	const mmCollideHUD::`vftable'
 		0x5B13B0	const mmGameMulti::`vftable'
 		0x5B1440	const mmNetObject::`vftable'
 		0x5B1488	const mmWaypointObject::`vftable'
 		0x5B14BC	const RadialGauge::`vftable'
 		0x5B14F0	const mmWaypointInstance::`vftable'
 		0x5B155C	const mmCheckpointInstance::`vftable'
 		0x5B15C8	const mmBillInstance::`vftable'
 		0x5B1634	const mmPowerupInstance::`vftable'
 		0x5B16A0	const dgBangerActive::`vftable'
 		0x5B16CC	const dgBangerActiveManager::`vftable'
 		0x5B1700	const dgBangerDataManager::`vftable'
 		0x5B1734	const ptxGlassBirthRules::`vftable'
 		0x5B1768	const dgBangerData::`vftable'
 		0x5B179C	const dgUnhitMtxBangerInstance::`vftable'
 		0x5B1814	const dgUnhitYBangerInstance::`vftable'
 		0x5B188C	const dgBangerManager::`vftable'
 		0x5B18C0	const dgHitBangerInstance::`vftable'
 		0x5B1930	const dgGlassInstance::`vftable'
 		0x5B19A8	const cityLevel::`vftable'
 		0x5B1A04	const dgRoadDecalInstance::`vftable'
 		0x5B1A80	const datAsciiTokenizer::`vftable'
 		0x5B1AD4	const sdlCommon::`vftable'
 		0x5B1B70	const lvlSDL::`vftable'
 		0x5B1C00	const asBirthRule::`vftable'
 		0x5B1C38	const fxShardManager::`vftable'
 		0x5B1C70	const asLineSparks::`vftable'
 		0x5B1C7C	const asParticles::`vftable'
 		0x5B1C90	const lvlInstance::`vftable'
 		0x5B1CFC	const lvlSky::`vftable'
 		0x5B1D24	const lvlLevel::`vftable'
 		0x5B1D90	const lvlLandmark::`vftable'
 		0x5B1E00	const lvlMaterial::`vftable'
 		0x5B1E0C	const lvlMaterialMgr::`vftable'
 		0x5B1E14	const dgPathSet::`vftable'
 		0x5B1E18	const lvlFixedAny::`vftable'
 		0x5B1E80	const lvlFixedRotY::`vftable'
 		0x5B1EE8	const lvlFixedMatrix::`vftable'
 		0x5B1F50	const lvlMultiRoomInstance::`vftable'
 		0x5B1FB8	const phCollider::`vftable'
 		0x5B1FD4	const phColliderBase::`vftable'
 		0x5B1FF0	const dgPhysManager::`vftable'{for `phPhysicsManager'}
 		0x5B2014	const dgPhysManager::`vftable'{for `asCullable'}
 		0x5B201C	const phPhysicsManager::`vftable'
 		0x5B2044	const dgBoundGeometry::`vftable'
 		0x5B20A0	const dgBoundBox::`vftable'
 		0x5B20FC	const dgBoundHotdog::`vftable'
 		0x5B2140	const dgBoundSphere::`vftable'
 		0x5B2194	const phColliderJointed::`vftable'
 		0x5B2408	const phBoundBox::`vftable'
 		0x5B2460	const phBoundPolygonal::`vftable'
 		0x5B24C0	const phBoundHotdog::`vftable'
 		0x5B250C	const phBoundSphere::`vftable'
 		0x5B2550	const phBoundGeometry::`vftable'
 		0x5B25AC	const datBaseTokenizer::`vftable'
 		0x5B25F8	const phBound::`vftable'
 		0x5B264C	const phBoundTerrain::`vftable'
 		0x5B26AC	const phBoundTerrainLocal::`vftable'
 		0x5B270C	const phMaterial::`vftable'
 		0x5B2718	const phMaterialMgr::`vftable'
 		0x5B2BBC	const asRoot::`vftable'
 		0x5B2BF0	const asNode::`vftable'
 		0x5B2C24	const asCullManager::`vftable'
 		0x5B2C68	const eqEventHandler::`vftable'
 		0x5B2C6C	const eqEventMonitor::`vftable'
 		0x5B2C78	const asUnderlay::`vftable'
 		0x5B2C80	const asCamera::`vftable'
 		0x5B2CB4	const asLinearCS::`vftable'
 		0x5B2CE8	const eqEventQ::`vftable'
 		0x5B2D08	_IID_IDirect3DBladeDevice
 		0x5B2D3C	const AgeDevice::`vftable'
 		0x5B2E04	const winDispatchable::`vftable'
 		0x5B2E7C	const datBinTokenizer::`vftable'
 		0x5B2EC8	const datTokenizer::`vftable'
 		0x5B2F30	const vehCarDamage::`vftable'
 		0x5B2F7C	const vehCarSim::`vftable'
 		0x5B2FB8	const vehCarModel::`vftable'
 		0x5B3034	const vehTransmission::`vftable'
 		0x5B307C	const aiAmbientVehicleAudio::`vftable'
 		0x5B30A0	const vehWheelPtx::`vftable'
 		0x5B30D4	const vehWheel::`vftable'
 		0x5B3120	const vehPoliceCarAudio::`vftable'
 		0x5B3164	const vehFeedback::`vftable'
 		0x5B318C	const vehGyro::`vftable'
 		0x5B31C0	const vehStuck::`vftable'
 		0x5B31F4	const vehSplash::`vftable'
 		0x5B3230	const vehTrailer::`vftable'{for `asNode'}
 		0x5B3264	const vehTrailer::`vftable'{for `dgPhysEntity'}
 		0x5B328C	const vehTrailerInstance::`vftable'
 		0x5B32F4	const vehEngine::`vftable'
 		0x5B333C	const vehAero::`vftable'
 		0x5B3370	const vehSuspension::`vftable'
 		0x5B33A4	const vehAxle::`vftable'
 		0x5B33D8	const vehDrivetrain::`vftable'
 		0x5B3418	const vehBound::`vftable'
 		0x5B3498	const vehCarAudio::`vftable'
 		0x5B34BC	const vehSemiCarAudio::`vftable'
 		0x5B34E0	const vehNitroCarAudio::`vftable'
 		0x5B353C	const UIMenu::`vftable'
 		0x5B3590	const MenuManager::`vftable'
 		0x5B35D0	const uiNavBar::`vftable'
 		0x5B3618	const UITextField::`vftable'
 		0x5B367C	const uiWidget::`vftable'
 		0x5B36E8	const UITextDropdown::`vftable'
 		0x5B3754	const UITextRoller::`vftable'
 		0x5B37BC	const UITextRoller2::`vftable'
 		0x5B3820	const UITextScroll::`vftable'
 		0x5B3884	const UICompositeScroll::`vftable'
 		0x5B38F0	const UIControlWidget::`vftable'
 		0x5B3954	const UISlider::`vftable'
 		0x5B39B8	const UIButton::`vftable'
 		0x5B3A1C	const UILabel::`vftable'
 		0x5B3A80	const BMLabel::`vftable'
 		0x5B3AE4	const UIIcon::`vftable'
 		0x5B3B48	const UIIconW::`vftable'
 		0x5B3BAC	const UIToggleButton::`vftable'
 		0x5B3C1C	const UIToggleButton2::`vftable'
 		0x5B3C90	const UIMexButton::`vftable'
 		0x5B3D04	const UIBMButton::`vftable'
 		0x5B3D68	const UICWArray::`vftable'
 		0x5B3DD4	const UIVScrollBar::`vftable'
 		0x5B3E38	const sfPointer::`vftable'
 		0x5B3E6C	const mmToolTip::`vftable'
 		0x5B3EA0	const TextDropWidget::`vftable'
 		0x5B3ED8	const mmDropDown::`vftable'
 		0x5B3F0C	const VSWidget::`vftable'
 		0x5B3F40	const mmSlider::`vftable'
 		0x5B3F74	const mmToggle::`vftable'
 		0x5B3FA8	const mmToggle2::`vftable'
 		0x5B3FDC	const GraphicsOptions::`vftable'
 		0x5B4040	const VehicleSelectBase::`vftable'
 		0x5B40A4	const AudioOptions::`vftable'
 		0x5B4100	const Dialog_Eject::`vftable'
 		0x5B4148	const Dialog_City2::`vftable'
 		0x5B4190	const Dialog_ReplayEdit::`vftable'
 		0x5B41E4	const Dialog_Replay::`vftable'
 		0x5B422C	const Dialog_Host::`vftable'
 		0x5B4274	const Dialog_Password::`vftable'
 		0x5B42C0	const Dialog_RaceEnvironment::`vftable'
 		0x5B4308	const Dialog_HallOfFame::`vftable'
 		0x5B4354	const Dialog_DriverRec::`vftable'
 		0x5B439C	const Dialog_Message::`vftable'
 		0x5B43E4	const Dialog_NewPlayer::`vftable'
 		0x5B442C	const Dialog_Serial::`vftable'
 		0x5B4474	const Dialog_ControlAssign::`vftable'
 		0x5B44BC	const Dialog_TCPIP::`vftable'
 		0x5B4508	const NetArena::`vftable'
 		0x5B4554	const HostRaceMenu::`vftable'
 		0x5B45A4	const ControlSetup::`vftable'
 		0x5B45FC	const ControlCustom::`vftable'
 		0x5B4654	const OptionsMenu::`vftable'
 		0x5B469C	const CrashCourseIntro::`vftable'
 		0x5B46E4	const ccStatus::`vftable'
 		0x5B4718	const CrashCourse::`vftable'
 		0x5B4764	const NetSelectMenu::`vftable'
 		0x5B47AC	const RaceMenu::`vftable'
 		0x5B47FC	const VehShowcase::`vftable'
 		0x5B4844	const Vehicle::`vftable'
 		0x5B488C	const AboutMenu::`vftable'
 		0x5B48E8	const MainMenu::`vftable'
 		0x5B4938	const RaceMenuBase::`vftable'
 		0x5B4988	const PUResults::`vftable'
 		0x5B49E0	const PUGraphics::`vftable'
 		0x5B4A28	const PUMain::`vftable'
 		0x5B4A70	const PURoster::`vftable'
 		0x5B4AB8	const PUQuit::`vftable'
 		0x5B4B00	const PUReplay::`vftable'
 		0x5B4B48	const PUKey::`vftable'
 		0x5B4B90	const PUReplaySave::`vftable'
 		0x5B4BD8	const PUChat::`vftable'
 		0x5B4C20	const PUControl::`vftable'
 		0x5B4C68	const PUDebug::`vftable'
 		0x5B4CB0	const PUOptions::`vftable'
 		0x5B4D04	const PUAudioOptions::`vftable'
 		0x5B4D4C	const PUExit::`vftable'
 		0x5B4D94	const PUMenuBase::`vftable'
 		0x5B4DE0	const OptionsBase::`vftable'
 		0x5B4E50	const AudSoundBase::`vftable'
 		0x5B4E84	const AudStream::`vftable'
 		0x5B4EB8	const AudMidi::`vftable'
 		0x5B4EEC	const AudStreamingMusic::`vftable'
 		0x5B4F20	const AudManagerBase::`vftable'
 		0x5B4F60	const Aud3DObjectManager::`vftable'
 		0x5B4FA4	const AudCreatureContainer::`vftable'
 		0x5B4FD4	const Aud3DObject::`vftable'
 		0x5B5020	const Aud3DAmbientObject::`vftable'
 		0x5B5038	const CLoader::`vftable'
 		0x5B5074	const CFileStream::`vftable'{for `IDirectMusicGetLoader'}
 		0x5B5084	const CFileStream::`vftable'{for `IStream'}
 		0x5B50BC	const IDirectMusicGetLoader::`vftable'
 		0x5B50CC	const CMemStream::`vftable'{for `IDirectMusicGetLoader'}
 		0x5B50DC	const CMemStream::`vftable'{for `IStream'}
 		0x5B5120	const AudManager::`vftable'
 		0x5B5178	const MixerCTL::`vftable'
 		0x5B517C	const mmDirSnd::`vftable'
 		0x5B5180	const CDMan::`vftable'
 		0x5B5188	const camPovCS::`vftable'
 		0x5B51CC	const camTrackCS::`vftable'
 		0x5B5220	const camViewCS::`vftable'
 		0x5B5254	const camPostCS::`vftable'
 		0x5B529C	const camPreCS::`vftable'
 		0x5B52E0	const camPointCS::`vftable'
 		0x5B5324	const camAICS::`vftable'
 		0x5B5368	const camPolarCS::`vftable'
 		0x5B53B0	const camCarCS::`vftable'
 		0x5B53F4	const camTransitionCS::`vftable'
 		0x5B5438	const camBaseCS::`vftable'
 		0x5B547C	const camAppCS::`vftable'
 		0x5B54C0	const Spline::`vftable'
 		0x5B5500	const mmPlayerData::`vftable'
 		0x5B5508	const mmCityList::`vftable'
 		0x5B550C	const mmVehList::`vftable'
 		0x5B5510	const mmMiscData::`vftable'
 		0x5B5518	const mmRecord::`vftable'
 		0x5B552C	const mmPlayerConfig::`vftable'
 		0x5B5534	const mmPlayerDirectory::`vftable'
 		0x5B553C	const mmPlayerCityRecord::`vftable'
 		0x5B5550	const mmVehInfo::`vftable'
 		0x5B5554	const mmCityInfo::`vftable'
 		0x5B5558	const mmInput::`vftable'
 		0x5B559C	const mmIODev::`vftable'
 		0x5B55A4	const mmFrictionFF::`vftable'
 		0x5B55B4	const mmCollideFF::`vftable'
 		0x5B55C4	const mmSpringFF::`vftable'
 		0x5B55D4	const mmRoadFF::`vftable'
 		0x5B55E4	const mmEffectFF::`vftable'
 		0x5B55F8	const mmTextNode::`vftable'
 		0x5B562C	const mmNumber::`vftable'
 		0x5B5660	const asMeshSetForm::`vftable'
 		0x5B5694	const mmVehicleForm::`vftable'
 		0x5B56C8	const mmMouseSteerBar::`vftable'
 		0x5B570C	city_ai_header
 		0x5B5768	const aiMap::`vftable'
 		0x5B57B4	const aiTrafficLightInstance::`vftable'
 		0x5B5830	const aiTrafficLightSet::`vftable'
 		0x5B5870	const aiPedAudio::`vftable'
 		0x5B58B4	const aiVehiclePlayer::`vftable'
 		0x5B590C	const aiCableCar::`vftable'
 		0x5B5960	const aiCableCarInstance::`vftable'
 		0x5B59DC	const dgUnhitBangerInstance::`vftable'
 		0x5B5A4C	const aiSubway::`vftable'
 		0x5B5AA0	const aiSubwayInstance::`vftable'
 		0x5B5BA4	const aiVehicleAmbient::`vftable'
 		0x5B5C14	const aiVehicleInstance::`vftable'
 		0x5B5C7C	const aiVehicleActive::`vftable'
 		0x5B5CA4	const aiVehicleManager::`vftable'
 		0x5B5CEC	const aiCityData::`vftable'
 		0x5B5CF0	const aiVehicle::`vftable'
 		0x5B5D44	const aiObstacle::`vftable'
 		0x5B5D84	const aiVehiclePhysics::`vftable'
 		0x5B5E24	const aiVehicleSpline::`vftable'
 		0x5B5E8C	const aiBanger::`vftable'
 		0x5B5EC0	const aiGoalAvoidPlayer::`vftable'
 		0x5B5ECC	const aiGoal::`vftable'
 		0x5B5EE4	const aiGoalRegainRail::`vftable'
 		0x5B5EFC	const aiGoalRandomDrive::`vftable'
 		0x5B5F1C	const aiGoalCollision::`vftable'
 		0x5B5F28	const aiVehicleData::`vftable'
 		0x5B5F5C	const aiStuck::`vftable'
 		0x5B5F90	_MM2_GUID
 		0x5B5FA0	_MM2_ZONESCORE_GUID
 		0x5B5FB0	_ZONEPROPERTY_LobbyGuid3
 		0x5B5FC0	_ZONEPROPERTY_GameOptions
 		0x5B5FD0	_ZONEPROPERTY_GameState
 		0x5B5FE0	_ZONEPROPERTY_GameNewHost
 		0x5B5FF0	_IID_IZoneScore
 		0x5B6000	_LIBID_ZONESCORECLIENTLib
 		0x5B6010	_CLSID_ZoneScore
 		0x5B6020	const asNetObject::`vftable'
 		0x5B6294	const gizBridge::`vftable'
 		0x5B630C	const gizBridgeMgr::`vftable'
 		0x5B6340	const gizSailboat::`vftable'
 		0x5B63A8	const gizSailboatMgr::`vftable'
 		0x5B63DC	const gizTrainCar::`vftable'
 		0x5B6454	const gizTrainMgr::`vftable'
 		0x5B6488	const gizFerry::`vftable'
 		0x5B6500	const gizFerryMgr::`vftable'
 		0x5B6534	const gizParkedCarMgr::`vftable'
 		0x5B6568	const mmBridgeAudio::`vftable'
 		0x5B6580	const gizInstance::`vftable'
 		0x5B65F8	const aiPedestrianInstance::`vftable'
 		0x5B6664	const pedRagdollMgr::`vftable'
 		0x5B66A4	const pedActive::`vftable'
 		0x5B66D8	const crAnimation::`vftable'
 		0x5B66DC	const crKinematicsBase::`vftable'
 		0x5B66F8	const crKinematics::`vftable'
 		0x5B6714	const crBodyDataBase::`vftable'
 		0x5B6718	const crBodyData::`vftable'
 		0x5B671C	const crLegData::`vftable'
 		0x5B6730	const crArmData::`vftable'
 		0x5B673C	const crHeadData::`vftable'
 		0x5B6748	const crSpineData::`vftable'
 		0x5B67EC	ModuleName
 		0x5B6D88	String1
 		0x5B6D8C	String2
 		0x5B6E28	_c_dfDIKeyboard
 		0x5B6E40	_c_dfDIMouse
 		0x5B6E58	_c_dfDIJoystick2
 		0x5B6E70	_c_dfDIJoystick
 		0x5B6E88	_IID_IUnknown
 		0x5B6E98	_IID_IPersistStream
 		0x5B6EA8	_IID_IStream
 		0x5B6EB8	_GUID_NULL
 		0x5B6EC8	_KSDATAFORMAT_SUBTYPE_DIRECTMUSIC
 		0x5B6ED8	_KSDATAFORMAT_SUBTYPE_MIDI
 		0x5B6EE8	_IID_IKsControl
 		0x5B6EF8	_IID_IDirectMusicSegment2
 		0x5B6F08	_IID_IDirectMusicPerformance2
 		0x5B6F18	_IID_IDirectMusicBand
 		0x5B6F28	_IID_IDirectMusicComposer
 		0x5B6F38	_IID_IDirectMusicChordMap
 		0x5B6F48	_IID_IDirectMusicStyle
 		0x5B6F58	_IID_IDirectMusicGraph
 		0x5B6F68	_IID_IDirectMusicTool
 		0x5B6F78	_IID_IDirectMusicPerformance
 		0x5B6F88	_IID_IDirectMusicTrack
 		0x5B6F98	_IID_IDirectMusicSegmentState
 		0x5B6FA8	_IID_IDirectMusicSegment
 		0x5B6FB8	_IID_IDirectMusicObject
 		0x5B6FC8	_IID_IDirectMusicGetLoader
 		0x5B6FD8	_IID_IDirectMusicLoader
 		0x5B6FE8	_GUID_DefaultGMCollection
 		0x5B6FF8	_GUID_PerfAutoDownload
 		0x5B7008	_GUID_PerfMasterGrooveLevel
 		0x5B7018	_GUID_PerfMasterVolume
 		0x5B7028	_GUID_PerfMasterTempo
 		0x5B7038	_GUID_SeedVariations
 		0x5B7048	_GUID_EnableTempo
 		0x5B7058	_GUID_DisableTempo
 		0x5B7068	_GUID_EnableTimeSig
 		0x5B7078	_GUID_DisableTimeSig
 		0x5B7088	_GUID_StandardMIDIFile
 		0x5B7098	_GUID_Clear_All_Bands
 		0x5B70A8	_GUID_Disable_Auto_Download
 		0x5B70B8	_GUID_Enable_Auto_Download
 		0x5B70C8	_GUID_ConnectToDLSCollection
 		0x5B70D8	_GUID_Unload
 		0x5B70E8	_GUID_Download
 		0x5B70F8	_GUID_MuteParam
 		0x5B7108	_GUID_IDirectMusicChordMap
 		0x5B7118	_GUID_IDirectMusicBand
 		0x5B7128	_GUID_TempoParam
 		0x5B7138	_GUID_TimeSignature
 		0x5B7148	_GUID_IDirectMusicStyle
 		0x5B7158	_GUID_RhythmParam
 		0x5B7168	_GUID_ChordParam
 		0x5B7178	_GUID_CommandParam2
 		0x5B7188	_GUID_CommandParam
 		0x5B7198	_GUID_NOTIFICATION_COMMAND
 		0x5B71A8	_GUID_NOTIFICATION_CHORD
 		0x5B71B8	_GUID_NOTIFICATION_MEASUREANDBEAT
 		0x5B71C8	_GUID_NOTIFICATION_PERFORMANCE
 		0x5B71D8	_GUID_NOTIFICATION_SEGMENT
 		0x5B71E8	_GUID_DirectMusicAllTypes
 		0x5B71F8	_CLSID_DirectMusicMuteTrack
 		0x5B7208	_CLSID_DirectMusicChordMapTrack
 		0x5B7218	_CLSID_DirectMusicBand
 		0x5B7228	_CLSID_DirectMusicBandTrack
 		0x5B7238	_CLSID_DirectMusicLoader
 		0x5B7248	_CLSID_DirectMusicSignPostTrack
 		0x5B7258	_CLSID_DirectMusicComposer
 		0x5B7268	_CLSID_DirectMusicChordMap
 		0x5B7278	_CLSID_DirectMusicMotifTrack
 		0x5B7288	_CLSID_DirectMusicStyleTrack
 		0x5B7298	_CLSID_DirectMusicCommandTrack
 		0x5B72A8	_CLSID_DirectMusicChordTrack
 		0x5B72B8	_CLSID_DirectMusicStyle
 		0x5B72C8	_CLSID_DirectMusicTimeSigTrack
 		0x5B72D8	_CLSID_DirectMusicSysExTrack
 		0x5B72E8	_CLSID_DirectMusicSeqTrack
 		0x5B72F8	_CLSID_DirectMusicTempoTrack
 		0x5B7308	_CLSID_DirectMusicGraph
 		0x5B7318	_CLSID_DirectMusicSegmentState
 		0x5B7328	_CLSID_DirectMusicSegment
 		0x5B7338	_CLSID_DirectMusicPerformance
 		0x5B7348	_GUID_DMUS_PROP_Volume
 		0x5B7358	_GUID_DMUS_PROP_LegacyCaps
 		0x5B7368	_GUID_DMUS_PROP_Effects
 		0x5B7378	_GUID_DMUS_PROP_WavesReverb
 		0x5B7388	_GUID_DMUS_PROP_MemorySize
 		0x5B7398	_GUID_DMUS_PROP_WritePeriod
 		0x5B73A8	_GUID_DMUS_PROP_WriteLatency
 		0x5B73B8	_GUID_DMUS_PROP_SamplePlaybackRate
 		0x5B73C8	_GUID_DMUS_PROP_SampleMemorySize
 		0x5B73D8	_GUID_DMUS_PROP_SynthSink_WAVE
 		0x5B73E8	_GUID_DMUS_PROP_SynthSink_DSOUND
 		0x5B73F8	_GUID_DMUS_PROP_INSTRUMENT2
 		0x5B7408	_GUID_DMUS_PROP_DLS2
 		0x5B7418	_GUID_DMUS_PROP_DLS1
 		0x5B7428	_GUID_DMUS_PROP_GS_Capable
 		0x5B7438	_GUID_DMUS_PROP_XG_Capable
 		0x5B7448	_GUID_DMUS_PROP_XG_Hardware
 		0x5B7458	_GUID_DMUS_PROP_GS_Hardware
 		0x5B7468	_GUID_DMUS_PROP_GM_Hardware
 		0x5B7478	_IID_IDirectMusic2
 		0x5B7488	_IID_IDirectMusicDownloadedInstrument
 		0x5B7498	_IID_IDirectMusicInstrument
 		0x5B74A8	_IID_IDirectMusicCollection
 		0x5B74B8	_IID_IDirectMusicDownload
 		0x5B74C8	_IID_IDirectMusicPortDownload
 		0x5B74D8	_IID_IDirectMusicThru
 		0x5B74E8	_IID_IDirectMusicPort
 		0x5B74F8	_IID_IDirectMusicBuffer
 		0x5B7508	_IID_IDirectMusic
 		0x5B7518	_CLSID_DirectMusicSynth
 		0x5B7528	_CLSID_DirectMusicCollection
 		0x5B7538	_CLSID_DirectMusic
 		0x5B7548	_IID_IReferenceClock
 		0x5B7558	_DS3DALG_HRTF_LIGHT
 		0x5B7568	_DS3DALG_HRTF_FULL
 		0x5B7578	_DS3DALG_NO_VIRTUALIZATION
 		0x5B7588	_IID_IKsPropertySet
 		0x5B7598	_IID_IDirectSoundNotify
 		0x5B75A8	_IID_IDirectSoundCaptureBuffer
 		0x5B75B8	_IID_IDirectSoundCapture
 		0x5B75C8	_IID_IDirectSound3DBuffer
 		0x5B75D8	_IID_IDirectSound3DListener
 		0x5B75E8	_IID_IDirectSoundBuffer
 		0x5B75F8	_IID_IDirectSound
 		0x5B7608	_CLSID_DirectSoundCapture
 		0x5B7618	_CLSID_DirectSound
 		0x5B7628	_DPAID_ComPort
 		0x5B7638	_DPAID_INetPort
 		0x5B7648	_DPAID_INetW
 		0x5B7658	_DPAID_INet
 		0x5B7668	_DPAID_ModemW
 		0x5B7678	_DPAID_Modem
 		0x5B7688	_DPAID_PhoneW
 		0x5B7698	_DPAID_Phone
 		0x5B76A8	_DPAID_LobbyProvider
 		0x5B76B8	_DPAID_ServiceProvider
 		0x5B76C8	_DPAID_TotalSize
 		0x5B76D8	_DPLPROPERTY_PlayerScore
 		0x5B76E8	_DPLPROPERTY_PlayerGuid
 		0x5B76F8	_DPLPROPERTY_LobbyGuid
 		0x5B7708	_DPLPROPERTY_MessagesSupported
 		0x5B7718	_CLSID_DirectPlayLobby
 		0x5B7728	_IID_IDirectPlayLobby3A
 		0x5B7738	_IID_IDirectPlayLobby3
 		0x5B7748	_IID_IDirectPlayLobby2A
 		0x5B7758	_IID_IDirectPlayLobby2
 		0x5B7768	_IID_IDirectPlayLobbyA
 		0x5B7778	_IID_IDirectPlayLobby
 		0x5B7788	_IID_IDirectPlay
 		0x5B7798	_DPSPGUID_MODEM
 		0x5B77A8	_DPSPGUID_SERIAL
 		0x5B77B8	_DPSPGUID_TCPIP
 		0x5B77C8	_DPSPGUID_IPX
 		0x5B77D8	_CLSID_DirectPlay
 		0x5B77E8	_IID_IDirectPlay4A
 		0x5B77F8	_IID_IDirectPlay4
 		0x5B7808	_IID_IDirectPlay3A
 		0x5B7818	_IID_IDirectPlay3
 		0x5B7828	_IID_IDirectPlay2A
 		0x5B7838	_IID_IDirectPlay2
 		0x5B7848	_GUID_HIDClass
 		0x5B7858	_GUID_MouseClass
 		0x5B7868	_GUID_MediaClass
 		0x5B7878	_GUID_KeyboardClass
 		0x5B7888	_IID_IDirectInputPIDDriver
 		0x5B7898	_IID_IDirectInputJoyConfig
 		0x5B78A8	_IID_IDirectInputEffectDriver
 		0x5B78B8	_GUID_CustomForce
 		0x5B78C8	_GUID_Friction
 		0x5B78D8	_GUID_Inertia
 		0x5B78E8	_GUID_Damper
 		0x5B78F8	_GUID_Spring
 		0x5B7908	_GUID_SawtoothDown
 		0x5B7918	_GUID_SawtoothUp
 		0x5B7928	_GUID_Triangle
 		0x5B7938	_GUID_Sine
 		0x5B7948	_GUID_Square
 		0x5B7958	_GUID_RampForce
 		0x5B7968	_GUID_ConstantForce
 		0x5B7978	_GUID_SysKeyboardEm2
 		0x5B7988	_GUID_SysKeyboardEm
 		0x5B7998	_GUID_SysMouseEm2
 		0x5B79A8	_GUID_SysMouseEm
 		0x5B79B8	_GUID_Joystick
 		0x5B79C8	_GUID_SysKeyboard
 		0x5B79D8	_GUID_SysMouse
 		0x5B79E8	_GUID_Unknown
 		0x5B79F8	_GUID_POV
 		0x5B7A08	_GUID_Key
 		0x5B7A18	_GUID_Button
 		0x5B7A28	_GUID_Slider
 		0x5B7A38	_GUID_RzAxis
 		0x5B7A48	_GUID_RyAxis
 		0x5B7A58	_GUID_RxAxis
 		0x5B7A68	_GUID_ZAxis
 		0x5B7A78	_GUID_YAxis
 		0x5B7A88	_GUID_XAxis
 		0x5B7A98	_IID_IDirectInputDevice7W
 		0x5B7AA8	_IID_IDirectInputDevice7A
 		0x5B7AB8	_IID_IDirectInputEffect
 		0x5B7AC8	_IID_IDirectInputDevice2W
 		0x5B7AD8	_IID_IDirectInputDevice2A
 		0x5B7AE8	_IID_IDirectInputDeviceW
 		0x5B7AF8	_IID_IDirectInputDeviceA
 		0x5B7B08	_IID_IDirectInput7W
 		0x5B7B18	_IID_IDirectInput7A
 		0x5B7B28	_IID_IDirectInput2W
 		0x5B7B38	_IID_IDirectInput2A
 		0x5B7B48	_IID_IDirectInputW
 		0x5B7B58	_IID_IDirectInputA
 		0x5B7B68	_CLSID_DirectInputDevice
 		0x5B7B78	_CLSID_DirectInput
 		0x5B7B88	_TID_DXFILEHeader
 		0x5B7B98	_IID_IDirectXFileBinary
 		0x5B7BA8	_IID_IDirectXFileDataReference
 		0x5B7BB8	_IID_IDirectXFileData
 		0x5B7BC8	_IID_IDirectXFileObject
 		0x5B7BD8	_IID_IDirectXFileSaveObject
 		0x5B7BE8	_IID_IDirectXFileEnumObject
 		0x5B7BF8	_IID_IDirectXFile
 		0x5B7C08	_CLSID_CDirectXFile
 		0x5B7C18	_TID_D3DRMRightHanded
 		0x5B7C28	_TID_D3DRMPropertyBag
 		0x5B7C38	_TID_D3DRMStringProperty
 		0x5B7C48	_TID_D3DRMExternalVisual
 		0x5B7C58	_TID_D3DRMProgressiveMesh
 		0x5B7C68	_TID_D3DRMUrl
 		0x5B7C78	_TID_D3DRMInlineData
 		0x5B7C88	_TID_D3DRMLightAttenuation
 		0x5B7C98	_TID_D3DRMLightPenumbra
 		0x5B7CA8	_TID_D3DRMLightRange
 		0x5B7CB8	_TID_D3DRMLightUmbra
 		0x5B7CC8	_TID_D3DRMAppData
 		0x5B7CD8	_TID_D3DRMCamera
 		0x5B7CE8	_TID_D3DRMLight
 		0x5B7CF8	_TID_D3DRMFrameRotation
 		0x5B7D08	_TID_D3DRMFrameVelocity
 		0x5B7D18	_TID_D3DRMFramePosition
 		0x5B7D28	_TID_D3DRMAnimationOptions
 		0x5B7D38	_TID_D3DRMTimedFloatKeys
 		0x5B7D48	_TID_D3DRMBoolean2d
 		0x5B7D58	_TID_D3DRMMeshFaceWraps
 		0x5B7D68	_TID_D3DRMBoolean
 		0x5B7D78	_TID_D3DRMMaterialWrap
 		0x5B7D88	_TID_D3DRMMeshVertexColors
 		0x5B7D98	_TID_D3DRMIndexedColor
 		0x5B7DA8	_TID_D3DRMTextureReference
 		0x5B7DB8	_TID_D3DRMTextureFilename
 		0x5B7DC8	_TID_D3DRMGuid
 		0x5B7DD8	_TID_D3DRMColorRGB
 		0x5B7DE8	_TID_D3DRMColorRGBA
 		0x5B7DF8	_TID_D3DRMMaterialPower
 		0x5B7E08	_TID_D3DRMMaterialEmissiveColor
 		0x5B7E18	_TID_D3DRMMaterialSpecularColor
 		0x5B7E28	_TID_D3DRMMaterialDiffuseColor
 		0x5B7E38	_TID_D3DRMMaterialAmbientColor
 		0x5B7E48	_TID_D3DRMFloatKeys
 		0x5B7E58	_TID_D3DRMAnimationKey
 		0x5B7E68	_TID_D3DRMAnimationSet
 		0x5B7E78	_TID_D3DRMAnimation
 		0x5B7E88	_TID_D3DRMMatrix4x4
 		0x5B7E98	_TID_D3DRMCoords2d
 		0x5B7EA8	_TID_D3DRMMeshNormals
 		0x5B7EB8	_TID_D3DRMMeshTextureCoords
 		0x5B7EC8	_TID_D3DRMMeshMaterialList
 		0x5B7ED8	_TID_D3DRMFrameTransformMatrix
 		0x5B7EE8	_TID_D3DRMFrame
 		0x5B7EF8	_TID_D3DRMMaterialArray
 		0x5B7F08	_TID_D3DRMMaterial
 		0x5B7F18	_TID_D3DRMMeshFace
 		0x5B7F28	_TID_D3DRMVector
 		0x5B7F38	_TID_D3DRMMesh
 		0x5B7F48	_TID_D3DRMInfo
 		0x5B7F58	_IID_IDirect3DRMWinDevice
 		0x5B7F68	_CLSID_CDirect3DRM
 		0x5B7F78	_IID_IDirect3DRM3
 		0x5B7F88	_IID_IDirect3DRM2
 		0x5B7F98	_IID_IDirect3DRM
 		0x5B7FA8	_IID_IDirect3DRMClippedVisual
 		0x5B7FB8	_IID_IDirect3DRMPicked2Array
 		0x5B7FC8	_IID_IDirect3DRMProgressiveMesh
 		0x5B7FD8	_IID_IDirect3DRMInterpolator
 		0x5B7FE8	_IID_IDirect3DRMShadow2
 		0x5B7FF8	_IID_IDirect3DRMShadow
 		0x5B8008	_IID_IDirect3DRMUserVisual
 		0x5B8018	_IID_IDirect3DRMAnimationArray
 		0x5B8028	_IID_IDirect3DRMFaceArray
 		0x5B8038	_IID_IDirect3DRMPickedArray
 		0x5B8048	_IID_IDirect3DRMLightArray
 		0x5B8058	_IID_IDirect3DRMVisualArray
 		0x5B8068	_IID_IDirect3DRMFrameArray
 		0x5B8078	_IID_IDirect3DRMViewportArray
 		0x5B8088	_IID_IDirect3DRMDeviceArray
 		0x5B8098	_IID_IDirect3DRMObjectArray
 		0x5B80A8	_IID_IDirect3DRMAnimationSet2
 		0x5B80B8	_IID_IDirect3DRMAnimationSet
 		0x5B80C8	_IID_IDirect3DRMAnimation2
 		0x5B80D8	_IID_IDirect3DRMAnimation
 		0x5B80E8	_IID_IDirect3DRMMaterial2
 		0x5B80F8	_IID_IDirect3DRMMaterial
 		0x5B8108	_IID_IDirect3DRMWrap
 		0x5B8118	_IID_IDirect3DRMTexture3
 		0x5B8128	_IID_IDirect3DRMTexture2
 		0x5B8138	_IID_IDirect3DRMTexture
 		0x5B8148	_IID_IDirect3DRMLight
 		0x5B8158	_IID_IDirect3DRMFace2
 		0x5B8168	_IID_IDirect3DRMFace
 		0x5B8178	_IID_IDirect3DRMMeshBuilder3
 		0x5B8188	_IID_IDirect3DRMMeshBuilder2
 		0x5B8198	_IID_IDirect3DRMMeshBuilder
 		0x5B81A8	_IID_IDirect3DRMMesh
 		0x5B81B8	_IID_IDirect3DRMVisual
 		0x5B81C8	_IID_IDirect3DRMFrame3
 		0x5B81D8	_IID_IDirect3DRMFrame2
 		0x5B81E8	_IID_IDirect3DRMFrame
 		0x5B81F8	_IID_IDirect3DRMViewport2
 		0x5B8208	_IID_IDirect3DRMViewport
 		0x5B8218	_IID_IDirect3DRMDevice3
 		0x5B8228	_IID_IDirect3DRMDevice2
 		0x5B8238	_IID_IDirect3DRMDevice
 		0x5B8248	_IID_IDirect3DRMObject2
 		0x5B8258	_IID_IDirect3DRMObject
 		0x5B8268	_CLSID_CDirect3DRMClippedVisual
 		0x5B8278	_CLSID_CDirect3DRMProgressiveMesh
 		0x5B8288	_CLSID_CDirect3DRMTextureInterpolator
 		0x5B8298	_CLSID_CDirect3DRMMaterialInterpolator
 		0x5B82A8	_CLSID_CDirect3DRMLightInterpolator
 		0x5B82B8	_CLSID_CDirect3DRMMeshInterpolator
 		0x5B82C8	_CLSID_CDirect3DRMFrameInterpolator
 		0x5B82D8	_CLSID_CDirect3DRMViewportInterpolator
 		0x5B82E8	_CLSID_CDirect3DRMShadow
 		0x5B82F8	_CLSID_CDirect3DRMUserVisual
 		0x5B8308	_CLSID_CDirect3DRMAnimationSet
 		0x5B8318	_CLSID_CDirect3DRMAnimation
 		0x5B8328	_CLSID_CDirect3DRMMaterial
 		0x5B8338	_CLSID_CDirect3DRMWrap
 		0x5B8348	_CLSID_CDirect3DRMTexture
 		0x5B8358	_CLSID_CDirect3DRMLight
 		0x5B8368	_CLSID_CDirect3DRMFace
 		0x5B8378	_CLSID_CDirect3DRMMeshBuilder
 		0x5B8388	_CLSID_CDirect3DRMMesh
 		0x5B8398	_CLSID_CDirect3DRMFrame
 		0x5B83A8	_CLSID_CDirect3DRMViewport
 		0x5B83B8	_CLSID_CDirect3DRMDevice
 		0x5B83C8	_GUID_DDMoreCaps
 		0x5B83D8	_GUID_Miscellaneous2Callbacks
 		0x5B83E8	_GUID_MotionCompCallbacks
 		0x5B83F8	_GUID_D3DParseUnknownCommandCallback
 		0x5B8408	_GUID_UserModeDriverPassword
 		0x5B8418	_GUID_UserModeDriverInfo
 		0x5B8428	_GUID_OptSurfaceUmodeInfo
 		0x5B8438	_GUID_OptSurfaceKmodeInfo
 		0x5B8448	_GUID_DDStereoMode
 		0x5B8458	_GUID_DDMoreSurfaceCaps
 		0x5B8468	_GUID_ZPixelFormats
 		0x5B8478	_GUID_D3DExtendedCaps
 		0x5B8488	_GUID_KernelCaps
 		0x5B8498	_GUID_KernelCallbacks
 		0x5B84A8	_GUID_NonLocalVidMemCaps
 		0x5B84B8	_GUID_D3DCallbacks3
 		0x5B84C8	_GUID_D3DCallbacks2
 		0x5B84D8	_GUID_VideoPortCaps
 		0x5B84E8	_GUID_ColorControlCallbacks
 		0x5B84F8	_GUID_VideoPortCallbacks
 		0x5B8508	_GUID_MiscellaneousCallbacks
 		0x5B8518	_IID_IDirect3DVertexBuffer7
 		0x5B8528	_IID_IDirect3DVertexBuffer
 		0x5B8538	_IID_IDirect3DViewport3
 		0x5B8548	_IID_IDirect3DViewport2
 		0x5B8558	_IID_IDirect3DViewport
 		0x5B8568	_IID_IDirect3DExecuteBuffer
 		0x5B8578	_IID_IDirect3DMaterial3
 		0x5B8588	_IID_IDirect3DMaterial2
 		0x5B8598	_IID_IDirect3DMaterial
 		0x5B85A8	_IID_IDirect3DLight
 		0x5B85B8	_IID_IDirect3DTexture2
 		0x5B85C8	_IID_IDirect3DTexture
 		0x5B85D8	_IID_IDirect3DDevice7
 		0x5B85E8	_IID_IDirect3DDevice3
 		0x5B85F8	_IID_IDirect3DDevice2
 		0x5B8608	_IID_IDirect3DDevice
 		0x5B8618	_IID_IDirect3DTnLHalDevice
 		0x5B8628	_IID_IDirect3DNullDevice
 		0x5B8638	_IID_IDirect3DRefDevice
 		0x5B8648	_IID_IDirect3DMMXDevice
 		0x5B8658	_IID_IDirect3DHALDevice
 		0x5B8668	_IID_IDirect3DRGBDevice
 		0x5B8678	_IID_IDirect3DRampDevice
 		0x5B8688	_IID_IDirect3D7
 		0x5B8698	_IID_IDirect3D3
 		0x5B86A8	_IID_IDirect3D2
 		0x5B86B8	_IID_IDirect3D
 		0x5B86C8	_IID_IDirectDrawVideoAccelerator
 		0x5B86D8	_IID_IDDVideoAcceleratorContainer
 		0x5B86E8	_IID_IDirectDrawSurfaceKernel
 		0x5B86F8	_IID_IDirectDrawKernel
 		0x5B8708	_DDVPTYPE_PHILIPS
 		0x5B8718	_DDVPTYPE_BROOKTREE
 		0x5B8728	_DDVPTYPE_CCIR656
 		0x5B8738	_DDVPTYPE_E_HREFL_VREFL
 		0x5B8748	_DDVPTYPE_E_HREFL_VREFH
 		0x5B8758	_DDVPTYPE_E_HREFH_VREFL
 		0x5B8768	_DDVPTYPE_E_HREFH_VREFH
 		0x5B8778	_IID_IDirectDrawVideoPort
 		0x5B8788	_IID_IDDVideoPortContainer
 		0x5B8798	_IID_IDirectDrawGammaControl
 		0x5B87A8	_IID_IDirectDrawColorControl
 		0x5B87B8	_IID_IDirectDrawClipper
 		0x5B87C8	_IID_IDirectDrawPalette
 		0x5B87D8	_IID_IDirectDrawPalette2
 		0x5B87E8	_IID_IDirectDrawOptSurface
 		0x5B87F8	_GUID_DirectDrawPaletteStream
 		0x5B8808	_GUID_DirectDrawSurfaceStream
 		0x5B8818	_IID_IDirectDrawFactory2
 		0x5B8828	_CLSID_DirectDrawFactory2
 		0x5B8838	_IID_IDirectDrawSurfaceNew
 		0x5B8848	_IID_IDirectDrawSurface7
 		0x5B8858	_IID_IDirectDrawSurface4
 		0x5B8868	_IID_IDirectDrawSurface3
 		0x5B8878	_IID_IDirectDrawSurface2
 		0x5B8888	_IID_IDirectDrawSurface
 		0x5B8898	_IID_IDirectDraw7
 		0x5B88A8	_IID_IDirectDraw4
 		0x5B88B8	_IID_IDirectDraw2
 		0x5B88C8	_IID_IDirectDraw
 		0x5B88D8	_CLSID_DirectDrawClipper
 		0x5B88E8	_CLSID_DirectDraw7
 		0x5B88F8	_CLSID_DirectDraw
 		0x5B8908	const Card2D::`vftable'
 		0x5B8940	const dgTrailerJoint::`vftable'{for `phJoint'}
 		0x5B8958	const dgTrailerJoint::`vftable'{for `asFileIO'}
 		0x5B8998	const phJoint::`vftable'
 		0x5B89B0	const asViewCS::`vftable'
 		0x5B89F0	const asDofCS::`vftable'
 		0x5B8A24	const asFileIO::`vftable'
 		0x5B8A48	const datRefCount::`vftable'
 		0x5B8A5C	const aiCableCarAudio::`vftable'
 		0x5B8A74	const aiSubwayAudio::`vftable'
 		0x5B8A98	const vehWheelCheap::`vftable'
 		0x5B8ADC	const mmCompCity::`vftable'
 		0x5B8B3C	const mmCompBase::`vftable'
 		0x5B8B9C	const mmCompReplay::`vftable'
 		0x5B8BFC	const mmCompRaceRecord::`vftable'
 		0x5B8C64	const mmCompDRecord::`vftable'
 		0x5B8CC4	const mmCompRoster::`vftable'
 		0x5B8D24	const DirSnd::`vftable'
 		0x5C11F8	__IMPORT_DESCRIPTOR_IMM32
 		0x5C120C	__IMPORT_DESCRIPTOR_KeRNeL32
 		0x5C1220	__IMPORT_DESCRIPTOR_USER32
 		0x5C1234	__IMPORT_DESCRIPTOR_SHELL32
 		0x5C1248	__IMPORT_DESCRIPTOR_DINPUT
 		0x5C125C	__IMPORT_DESCRIPTOR_DPLAYX
 		0x5C1270	__IMPORT_DESCRIPTOR_WINMM
 		0x5C1284	__IMPORT_DESCRIPTOR_GDI32
 		0x5C1298	__IMPORT_DESCRIPTOR_ADVAPI32
 		0x5C12AC	__IMPORT_DESCRIPTOR_ole32
 		0x5C12C0	__IMPORT_DESCRIPTOR_DSOUND
 		0x5C28D4	char * APPTITLE
 		0x5C28D8	char * DEFAULT_CITY
 		0x5C28DC	char * VERSION_STRING
 		0x5C28E0	char const * const szMagicName
 		0x5C2934	Name
 		0x5C2A64	Operation
 		0x5C2CF4	LibFileName
 		0x5C2D00	ProcName
 		0x5C36A8	SubKey
 		0x5C36E4	ValueName
 		0x5C4EDC	pszFaceName
 		0x5C56AC	char const * * dgGameModeNames
 		0x5C5708	public: static float cityLevel::sm_SDLVLowThresh
 		0x5C570C	public: static float cityLevel::sm_SDLLowThresh
 		0x5C5710	public: static float cityLevel::sm_SDLMedThresh
 		0x5C571C	public: static float lvlInstance::sm_ObjNoDrawThresh
 		0x5C5720	bool sm_PerRoomLighting
 		0x5C5721	bool sm_LightInstances
 		0x5C5722	bool sm_EnableFastIso
 		0x5C5723	bool sm_EnableEnvMaps
 		0x5C5724	unsigned int sm_FogColor
 		0x5C5728	public: static int cityLevel::sm_LightQuality
 		0x5C6030	public: static bool lvlAiMap::m_BevelMode
 		0x5C6034	char * * m_StopPropName
 		0x5C6520	public: static struct asMeshCardVertex * asMeshCardInfo::sQuad
 		0x5C664C	private: static bool lvlInstance::sm_EnableShadows
 		0x5C6650	unsigned int gInstanceAlignMask
 		0x5C6654	public: static float lvlInstance::sm_ObjMaxThresh
 		0x5C6658	public: static float lvlInstance::sm_ObjVLowThresh
 		0x5C665C	public: static float lvlInstance::sm_ObjLowThresh
 		0x5C6660	public: static float lvlInstance::sm_ObjMedThresh
 		0x5C684C	char * * time_weather_variants
 		0x5C9EBC	vglIndices
 		0x5CA2E4	public: static void (__cdecl* datParser::sm_Errorf)(char const *,...)
 		0x5CA3EC	bool pageFlip
 		0x5CA3ED	bool bWinBorder
 		0x5CA3EE	bool useMultiTexture
 		0x5CA3F0	ClassName
 		0x5CA664	bool enableHWTnL
 		0x5CA688	bDeviceLog
 		0x5CA730	Caption
 		0x5CA740	Text
 		0x5CC25C	WindowName
 		0x5CC638	ddPixelFormats
 		0x5CD38C	class gfxImage * (__cdecl* gfxLoadImage)(char const *,bool)
 		0x5CD530	struct gfxFontInfo SYSFONT
 		0x5CD600	private: static int gfxRenderState::sm_MaxActiveLights
 		0x5CD604	private: static int gfxRenderState::sm_MaxLights
 		0x5CD680	class gfxImage * (__cdecl* gfxPrepareImage)(class gfxImage *,char const *,bool)
 		0x5CD6D0	protected: static unsigned char gfxPacket::sm_VertBits
 		0x5CD6D1	protected: static unsigned char gfxPacket::sm_NormBits
 		0x5CD6D2	protected: static unsigned char gfxPacket::sm_CpvBits
 		0x5CD6D3	protected: static unsigned char gfxPacket::sm_TexCoordBits
 		0x5CDDE4	public: static bool ioInput::bUseJoystick
 		0x5CE760	private: static bool datAssetManager::sm_IgnorePrefix
 		0x5CE81C	void (__cdecl* datDisplayUsed)(char const *)
 		0x5CE820	private: static float datTimeManager::Seconds
 		0x5CE824	private: static float datTimeManager::ActualSeconds
 		0x5CE828	private: static float datTimeManager::InvSeconds
 		0x5CE82C	private: static float datTimeManager::FPS
 		0x5CE830	private: static float datTimeManager::SampleStep
 		0x5CE834	private: static float datTimeManager::ClampMax
 		0x5CE838	private: static float datTimeManager::ClampMin
 		0x5CE83C	private: static unsigned int datTimeManager::OverSamples
 		0x5CE840	private: static bool datTimeManager::FirstFrame
 		0x5CEB6C	public: static void (__cdecl* datBaseTokenizer::sm_Errorf)(char const *,...)
 		0x5CEB70	public: static int datBaseTokenizer::CommentChar
 		0x5CECF0	void (__cdecl* PrintString)(char const *)
 		0x5CECF4	lpOutputString
 		0x5CED24	void (__cdecl* Printer)(int,char const *,char *)
 		0x5CED64	OutputString
 		0x5CED78	private: static struct coreFileMethods const * const Stream::sm_DefaultOpenMethods
 		0x5CED7C	private: static struct coreFileMethods const * const Stream::sm_DefaultCreateMethods
 		0x5CED88	struct coreFileMethods memFile
 		0x5CEE28	struct coreFileMethods coreFileStandard
 		0x5CEE50	private: static float vehCarDamage::RelaxTime
 		0x5CEE54	private: static float vehCarDamage::ParticleMultiplier
 		0x5CEE58	private: static bool vehCarDamage::bWobble
 		0x5CEF3C	float MetricFactor
 		0x5CF604	public: static char * vehWheelPtx::TexName
 		0x5CF608	public: static char * * vehWheelPtx::PtxName
 		0x5CFB1C	public: static float vehDrivetrain::diffRatioMax
 		0x5CFB20	public: static float vehDrivetrain::diffRatioMaxHighSpeed
 		0x5CFB24	public: static float vehDrivetrain::diffRatioHighSpeedLevel
 		0x5CFF90	public: static float UIMenu::UI_LEFT_MARGIN
 		0x5CFF94	public: static float UIMenu::UI_LEFT_MARGIN2
 		0x5CFF98	public: static float UIMenu::UI_TOP_MARGIN
 		0x5CFF9C	public: static float UIMenu::UI_BOTTOM_MARGIN
 		0x5CFFA0	public: static float UIMenu::WIDGET_WIDTH
 		0x5CFFA4	public: static float UIMenu::WIDGET_HEIGHT
 		0x5D004C	String
 		0x5D01E4	CommandLine
 		0x5D18D0	Parameters
 		0x5D18F4	File
 		0x5D4814	char * * vehLoadNameList
 		0x5D4A14	gfxObjectDetailMultiplier
 		0x5DA768	struct coreFileMethods zipFile
 		0x5DCB58	__ctype
 		0x5DCD5C	cbMultiByte
 		0x5DD16C	lpMultiByteStr
 		0x5DDEA4	private: static float ltLight::GlowScale
 		0x5DDEA8	private: static float ltLight::GlowIntensity
 		0x5DDEAC	private: static float ltLight::AmbientScale
 		0x5DDEB4	private: static float ltLight::DiffuseMinIntensity
 		0x5DDEB8	private: static float ltLight::DiffuseMaxIntensity
 		0x5DDEC0	private: static int ltLight::NumGfxLights
 		0x5DE340	struct tag_fd * aOutputFormats
 		0x5E0CC4	int (__cdecl* __VtResumeSampling)(void)
 		0x5E0CC8	void * pShadowMem
 		0x5E0CCC	class gfxBitmap * splash_bg
 		0x5E0CD8	int (__cdecl* __VtPauseSampling)(void)
 		0x5E0CF8	bool NeedStartup
 		0x5E0CF9	bool ZoneStartup
 		0x5E0CFA	unsigned char GraphicsChange
 		0x5E0CFB	unsigned char GraphicsPreviousMenu
 		0x5E0D08	private: static class mmGameManager * mmGameManager::Instance
 		0x5E0D28	int XcamCheat
 		0x5E0D3C	int RestoreCityCam
 		0x5E0D40	class mmPlayer * PLAYER
 		0x627248	private: static class mmReplayManager * mmReplayManager::Instance
 		0x62762C	private: static bool RadialGauge::bDebugPivot
 		0x627630	protected: static class dgBangerActiveManager * dgBangerActiveManager::Instance
 		0x627670	protected: static class dgBangerDataManager * dgBangerDataManager::Instance
 		0x627678	protected: static class dgBangerManager * dgBangerManager::Instance
 		0x627680	private: static class dgTreeRenderer * dgTreeRenderer::sm_Instance
 		0x627688	private: static class dgGlassInstance * * dgGlassInstance::sm_ActiveGlassInstance
 		0x6276D4	private: static class ptxGlass * dgGlassInstance::sm_GlassParticles
 		0x6276E8	private: static class gfxTexture * dgGlassInstance::sm_Texture
 		0x6276EC	bool EnableTextureVariantHandler
 		0x6276F8	public: static struct dgStatePack * dgStatePack::Instance
 		0x627700	private: static int cityLevel::sm_LastPvsRoom
 		0x628728	private: static class lvlSky cityLevel::sm_Sky
 		0x6287D0	int sm_WarpCount
 		0x6287D8	struct gfxLight KeyLight
 		0x628840	struct gfxLight Fill1Light
 		0x6288A8	struct gfxLight Fill2Light
 		0x628918	unsigned short * sm_FirstWarp
 		0x629928	private: static class lvlSDL cityLevel::SDL
 		0x629998	private: static class Vector3 cityLevel::sm_Lighting
 		0x6299A8	class cityTimeWeatherLighting (* TIMEWEATHERS)[16]
 		0x629E68	struct __unnamed * sm_WarpList
 		0x62AE68	private: static unsigned char * cityLevel::sm_PvsBuffer
 		0x62B070	bool sm_EnablePVS
 		0x62B074	unsigned char * * sm_PVS
 		0x62B079	bool LAME_WHEELS
 		0x62B090	public: static class Vector3 sdlCommon::sm_CamPos
 		0x62B09C	protected: static int sdlPoly::sm_Count
 		0x62B0A0	public: static unsigned int * sdlCommon::sm_LightTable
 		0x6311A8	private: static class sdlCommon * sdlCommon::sm_Instance
 		0x6311B0	private: static class lvlSDL * cityPropulator::sm_SDL
 		0x631580	public: static struct lvlAiCurrent lvlAiMap::m_Current
 		0x631588	public: static unsigned int lvlAiMap::m_RoadCount
 		0x63158C	public: static class lvlAiRoad * lvlAiMap::m_AiRoads
 		0x631590	protected: static class fxShardManager * * fxShardManager::Instances
 		0x631630	protected: static int fxShardManager::NumInstances
 		0x631638	class HashTable SLH
 		0x631678	private: static char * * lvlProgress::sm_SubTaskName
 		0x655D9C	protected: static class lvlLevel * lvlLevel::sm_Singleton
 		0x655DA0	protected: static bool lvlLevel::sm_PhysicsMode
 		0x65D9DC	public: static class dgPhysManager * dgPhysManager::m_pInst
 		0x65D9E0	public: static class lvlInstance * dgPhysManager::PlayerInst
 		0x661350	class lvlMaterialMgr * lvlMaterialMgr::Instance
 		0x6614D4	char * ExecPath
 		0x661738	class asRoot ROOT
 		0x661784	protected: static class asCullManager * asCullManager::Instance
 		0x661788	public: static class eqEventHandler * eqEventHandler::SuperQ
 		0x6617A8	private: static class asLinearCS asLinearCS::RootFrame
 		0x661828	private: static class asLinearCS * * asLinearCS::FrameStack
 		0x6618AC	private: static class Matrix34 * asLinearCS::CurrentMatrix
 		0x661928	unsigned int vglCloudMapEnable
 		0x661930	class Matrix44 vglOffset
 		0x661970	void (__cdecl* vglVertex)(float,float,float)
 		0x661974	unsigned int vglCurrentColor
 		0x6619C0	vglNumBatches
 		0x6619C4	vglTextures
 		0x661AC4	vglListThing
 		0x661B44	vglVertexBuffer
 		0x681B44	vglVertexFVF
 		0x681B48	vglPrimListThing
 		0x682B48	struct vglVCT1_t * vglVCT1
 		0x682B4C	float vglCurrentNZ
 		0x682B50	float vglCurrentNX
 		0x682B54	float vglCurrentNY
 		0x682B58	int vglCount
 		0x682B5C	float vglCurrentT
 		0x682B60	float vglCurrentS
 		0x682B64	bool vglUseCloudMap
 		0x682B68	struct vglVNT1_t * vglVNT1
 		0x682B74	class gfxTexture * vglCloudMapTexture
 		0x682B78	vglDrawMode
 		0x682B84	vglCountThing
 		0x682F98	class Matrix44 * mtxstack
 		0x682F9C	struct IDirectDrawSurface7 * lpdsBack2
 		0x682FA0	struct HWND__ * hwndParent
 		0x682FA4	struct IDirectDrawSurface7 * lpdsZ
 		0x682FA8	char (* interfaceNames)[32]
 		0x6830A8	struct IDirectDraw7 * lpDD
 		0x6830AC	struct IDirect3D7 * lpD3D
 		0x6830B0	struct IDirectDrawSurface7 * lpdsFront
 		0x6830B8	struct HWND__ * hwndMain
 		0x6830BC	struct IDirectDrawSurface7 * lpdsBack
 		0x6830C4	struct IDirectDrawClipper * lpClip
 		0x6830C8	struct IDirect3DDevice7 * lpD3DDev
 		0x6830CC	struct IDirectDrawSurface7 * lpdsRend
 		0x6830D0	bool inWindow
 		0x6830D1	bool isMaximized
 		0x6830D2	bool tripleBuffer
 		0x6830D3	bool useReference
 		0x6830D4	bool useSoftware
 		0x6830D5	bool useAgeSoftware
 		0x6830D6	bool useBlade
 		0x6830D7	bool useSysMem
 		0x6830D8	int useInterface
 		0x6830DC	int interfaceCount
 		0x6830E4	private: static int gfxPipeline::m_ZDepth
 		0x6830E8	void (__cdecl* gfxLostCallback)(void)
 		0x6830EC	private: static int gfxPipeline::m_X
 		0x6830F0	struct ATOM ATOM_class
 		0x6830F4	private: static float gfxPipeline::m_fWidth
 		0x6830F8	private: static int gfxPipeline::m_ColorDepth
 		0x6830FC	public: static class gfxViewport * gfxPipeline::VP
 		0x683100	private: static int gfxPipeline::m_iHeight
 		0x683104	int gfxDebug
 		0x683108	iconId
 		0x68310C	public: static class gfxViewport * gfxPipeline::OrthoVP
 		0x683110	private: static int gfxPipeline::m_Y
 		0x683114	private: static unsigned int gfxPipeline::m_EvtFlags
 		0x683120	private: static float gfxPipeline::m_fHeight
 		0x683124	private: static class gfxViewport * gfxPipeline::m_Viewport
 		0x683128	private: static int gfxPipeline::m_iWidth
 		0x683130	struct gfxInterface * gfxInterfaces
 		0x6844B0	int gfxMinScreenWidth
 		0x6844B4	bool g_VisualizeZ
 		0x6844B8	void (__cdecl* gfxRestoreCallback)(void)
 		0x6844BC	struct _GUID * lpInterfaceGUID
 		0x6844C0	int gfxInterfaceCount
 		0x6844C4	bool g_Tex565
 		0x6844C8	int gfxInterfaceChoice
 		0x6844CC	int gfxMinScreenHeight
 		0x6844D0	bool g_Tex555
 		0x6844D4	int gfxInterfaceEnumIdx
 		0x6844D8	int gfxMaxScreenHeight
 		0x6844E0	struct _GUID sInterfaceGUID
 		0x6844F0	int (__stdcall* gfxDDEnumCallback)(struct _GUID *,char *,char *,void *)
 		0x6844F4	private: static class gfxTexture const * const gfxPipeline::m_RenderTarget
 		0x6844F8	bool useNativeVBs
 		0x6844FC	int gfxMaxScreenWidth
 		0x684500	bool sm_UseInternal
 		0x684501	bool useHWTnL
 		0x684518	long (__stdcall* lpDDCreate)(struct GUID *,void *,struct IID const &,struct IUnknown *)
 		0x68451D	bool novblank
 		0x684520	public: static struct gfxVertexBuffer * gfxVertexBuffer::sm_First
 		0x684524	private: static bool gfxTexture::sm_UseInternalCache
 		0x684528	private: static unsigned int gfxTextureCacheEntry::sm_CurrentTime
 		0x68452C	private: static class gfxTextureCachePool * gfxTexture::sm_FirstPool
 		0x684D34	public: static bool gfxTexture::sm_EnableSetLOD
 		0x684D35	private: static unsigned char gfxTexture::sm_LOD
 		0x684D36	public: static bool gfxTexture::sm_Allow32
 		0x684D38	private: static class gfxTexture * gfxTexture::sm_First
 		0x684D3C	private: static class gfxTexture * gfxTexture::sm_FirstActive
 		0x684D40	private: static class gfxBitmap * gfxBitmap::sm_First
 		0x684D44	public: static bool gfxImage::sm_Use565
 		0x684D48	public: static class gfxImage * gfxImage::sm_Font
 		0x684D4C	tga_palette
 		0x68504C	tex_palette
 		0x68544C	int gLoadImageMem
 		0x685450	bool g_Allow8BitImages
 		0x685454	font_texture
 		0x685458	font_width
 		0x68545C	font_height
 		0x685460	private: static class Matrix44 gfxRenderState::sm_Camera
 		0x6854A0	class gfxRenderStateData LASTRSTATE
 		0x6854F0	private: static bool gfxRenderState::sm_SupportsBlendWithOne
 		0x6854F8	private: static class Matrix44 gfxRenderState::sm_Composite
 		0x685538	private: static class Matrix44 gfxRenderState::sm_World
 		0x685578	public: static struct gfxLight gfxLight::Sun
 		0x685620	private: static class Matrix44 gfxRenderState::sm_FullComposite
 		0x685660	private: static class Matrix44 gfxRenderState::sm_View
 		0x6856A0	class gfxRenderState RSTATE
 		0x685738	private: static class Matrix44 gfxRenderState::sm_Modelview
 		0x685778	private: static int gfxRenderState::m_Touched
 		0x68577C	private: static int gfxRenderState::sm_MaxBlendMatrices
 		0x685788	private: static int gfxRenderState::sm_MaxTextures
 		0x68578C	private: static float gfxPipeline::FadeValue
 		0x685790	private: static unsigned int gfxPipeline::StartFadeColor
 		0x685794	private: static unsigned int gfxPipeline::EndFadeColor
 		0x685798	private: static float gfxPipeline::FadeSpeed
 		0x68579C	private: static unsigned int gfxPipeline::FadeColor
 		0x6857A0	class HashTable TexHash
 		0x6857B8	class HashTable BitmapHash
 		0x6857D0	gfxTexReduceSize
 		0x6857D4	float gfxLoadImageTime
 		0x6857D8	bool gfxForceLVERTEX
 		0x6857DC	protected: static float gfxPacket::sm_TexCoordScale
 		0x685CE0	protected: static float gfxPacket::sm_VertScale
 		0x685CE4	int vbtableCount
 		0x6A1CF0	struct IDirect3DVertexBuffer7 * * vblist
 		0x6A20F8	class HashTable MovieHash
 		0x6A2110	protected: static class gfxTextureMovie * gfxTextureMovie::sm_First
 		0x6A2A60	struct IDirect3DDevice7 * lpD3DDevSoftware
 		0x6A3874	keybDI
 		0x6A3878	keybDev
 		0x6A3880	struct IDirectInputA * lpDI
 		0x6A38B8	mouseDev
 		0x6A38CC	private: static int ioMouse::m_dX
 		0x6A38D0	private: static bool ioMouse::m_UseWindow
 		0x6A38D4	private: static float ioMouse::m_InvHeight
 		0x6A38D8	private: static int ioMouse::m_Y
 		0x6A38DC	private: static int ioMouse::m_X
 		0x6A38E0	private: static unsigned int ioMouse::m_Buttons
 		0x6A38E4	private: static unsigned int ioMouse::m_LastButtons
 		0x6A38E8	private: static int ioMouse::m_dZ
 		0x6A38EC	private: static float ioMouse::m_InvWidth
 		0x6A38F0	private: static int ioMouse::m_dY
 		0x6A38F4	private: static unsigned int ioMouse::m_WindowButtons
 		0x6A38F8	mouseDI
 		0x6A3900	private: static class ioPad * ioPad::PADS
 		0x6A3961	private: static bool ioPad::sm_UseKeymap
 		0x6A3968	private: static class ioJoystick * ioJoystick::STICKS
 		0x6A3AA8	int joyDebug
 		0x6A3AAC	private: static int ioJoystick::StickCount
 		0x6A3AB0	void (__cdecl* LogRandomCalls)(void)
 		0x6A3AB4	int saveSeed
 		0x6A3AB8	void (__cdecl* oldLog)(void)
 		0x6A3ABC	int secondarySeed
 		0x6A3AC0	int gRandSeed
 		0x6A3B8C	private: static char * datAssetManager::sm_Path
 		0x6A3C0C	int assetDebug
 		0x6A3C10	private: static class HashTable datArgParser::ArgHash
 		0x6A3C28	public: static char * * datArgParser::Argv
 		0x6A3C30	public: static int datArgParser::Argc
 		0x6A3C34	int datCurrentMemoryAlign
 		0x6A3C38	int datCurrentMemoryBucket
 		0x6A3C3C	private: static float datTimeManager::PrevElapsedTime
 		0x6A3C40	private: static float datTimeManager::ElapsedTime
 		0x6A3C44	private: static int datTimeManager::TempOverSampleAmount
 		0x6A3C48	private: static class Timer datTimeManager::Time
 		0x6A3C4C	private: static float datTimeManager::TempSeconds
 		0x6A3C50	private: static unsigned int datTimeManager::FrameCount
 		0x6A3C54	private: static bool datTimeManager::ShowFrame
 		0x6A3C55	private: static bool datTimeManager::FrameStep
 		0x6A3C58	private: static enum datTimeManager::EnumTimeMode datTimeManager::Mode
 		0x6A3C5C	private: static bool datTimeManager::TempOverSampling
 		0x6A3C60	private: static class HashTable * HashTable::First
 		0x6A3CF4	dwPriorityClass
 		0x6A3CF8	nPriority
 		0x6A3D00	public: static float Timer::TicksToSeconds
 		0x6A3D04	private: static float Timer::TicksToMilliseconds
 		0x6A3D10	class datCallback NullCallback
 		0x6A3D38	void (__cdecl* gFatalMessageHandler)(char const *)
 		0x6A3D3C	b_popUpErrors
 		0x6A3D44	beforeMsgBoxCB
 		0x6A3D48	afterMsgBoxCB
 		0x6A3D4C	private: static bool datOutput::OutputSent
 		0x6A3EB8	private: static class Stream * Stream::sm_Streams
 		0x6A3EBC	private: static char (* Stream::sm_Buffers)[4096]
 		0x6AFED4	private: static class asBirthRule * vehCarDamage::EngineSmokeRule
 		0x6AFED8	private: static int vehCarDamage::EngineSmokeRuleRef
 		0x6AFEF4	private: static char * aiAmbientVehicleAudio::s_CSVCatString
 		0x6AFF08	private: static class Aud3DManagerData<class vehHornAudio> * * aiAmbientVehicleAudio::s_ppHornAudioContainer
 		0x6AFF0C	private: static class Aud3DManagerData<class AudCreature> * * aiAmbientVehicleAudio::s_ppAudCreatureContainer
 		0x6AFF10	private: static class Aud3DManagerData<class aiEngineAudio> * * aiAmbientVehicleAudio::s_ppEngineAudioContainer
 		0x6AFF14	private: static class Aud3DManagerData<class AudImpact> * * aiAmbientVehicleAudio::s_ppAudImpactContainer
 		0x6AFF18	private: static int aiAmbientVehicleAudio::s_iNumHornAudioContainers
 		0x6AFF1C	private: static int aiAmbientVehicleAudio::s_iNumEngineAudioContainers
 		0x6AFF20	private: static int aiAmbientVehicleAudio::s_iNumAudCreatureContainers
 		0x6AFF24	private: static int aiAmbientVehicleAudio::s_iNumAudImpactContainers
 		0x6AFF28	private: static int aiAmbientVehicleAudio::s_iVoiceFileNum
 		0x6AFF34	private: static int vehCarAudioContainer::s_iNumPoliceNames
 		0x6AFF38	private: static int vehCarAudioContainer::s_iNumSemiNames
 		0x6AFF40	private: static char * vehCarAudioContainer::s_acSirenCSVName
 		0x6AFFA0	private: static bool vehCarAudioContainer::s_bTypesRegistered
 		0x6AFFA1	private: static bool vehCarAudioContainer::s_bAlwaysNitro
 		0x6AFFA4	private: static char * * vehCarAudioContainer::s_ppSemiName
 		0x6AFFA8	private: static char * * vehCarAudioContainer::s_ppPoliceName
 		0x6AFFAC	public: static class asBirthRule * * vehWheelPtx::Rule
 		0x6AFFE0	float _fCopUpdate
 		0x6AFFE4	private: static int vehPoliceCarAudio::s_iNumCopsPursuingPlayer
 		0x6B012C	public: static class MenuManager * MenuManager::Instance
 		0x6B0130	menu_fg_color
 		0x6B01D0	hObject
 		0x6B0428	int gfxRendererChoice
 		0x6B044C	int interfaceChoice
 		0x6B0454	unsigned int mmCpuSpeed
 		0x6B0468	bool NeedFullShutdown
 		0x6B0568	hHandle
 		0x6B05C0	public: static class mmRaceData RaceMenuBase::CircuitData
 		0x6B0A78	public: static class mmRaceData RaceMenuBase::RaceData
 		0x6B0F30	public: static class mmRaceData RaceMenuBase::BlitzData
 		0x6B1464	private: static class audManager * AudSoundBase::s_pAgeAudioManager
 		0x6B1468	private: static char * AudSoundBase::s_pacDefSubPath
 		0x6B146C	private: static char * AudSoundBase::s_pacDefExtension
 		0x6B1474	class AudManagerBase * AUDMGRPTR
 		0x6B1478	class AudStreamingMusic * AUDMUSICPTR
 		0x6B1494	class Aud3DObjectManager * AUD3DOBJMGRPTR
 		0x6B15D0	class AudManager * MMAUDMGRPTR
 		0x6B15EC	class MMDMusicManager * MUSICMANAGERPTR
 		0x6B1610	class mmStatePack MMSTATE
 		0x6B1614	raceId
 		0x6B1618	trafficDensity
 		0x6B161C	pedestrianDensity
 		0x6B1620	copDensity
 		0x6B1624	opponentDensity
 		0x6B165C	gfxTextureQuality
 		0x6B1664	timeOfDay
 		0x6B1668	weatherType
 		0x6B1670	audioFlags
 		0x6B1674	pedestriansEnabled
 		0x6B167C	cityName
 		0x6B16A4	cityName2
 		0x6B16CC	replayName
 		0x6B16F4	vehicleId
 		0x6B16F8	inputDevice
 		0x6B1720	vehicleName
 		0x6B1770	vehiclePaintjob
 		0x6B1774	netName
 		0x6B17C8	splashScreen
 		0x6B17D0	soundFxVolume
 		0x6B17D4	audioBalance
 		0x6B17D8	musicVolume
 		0x6B17DC	numAudioChannels
 		0x6B17F2	audDeviceName
 		0x6B18BA	hasMusicCD
 		0x6B18C4	cnr_team
 		0x6B18C8	cnr_timeLimit
 		0x6B18CC	cnr_pointLimit
 		0x6B18D0	cnr_goldMass
 		0x6B1983	iconState
 		0x6B1986	bHudOrient
 		0x6B1987	bHudZoomIn
 		0x6B1990	gfxFarClip
 		0x6B1994	gfxEnableSky
 		0x6B1998	gxLightQuality
 		0x6B199C	gfxUsePortals
 		0x6B19A0	gfxObjectDetail
 		0x6B19A4	gfxUseEnvMap
 		0x6B19A8	gfxCloudShadows
 		0x6B19AC	bCheating
 		0x6B19B4	unlockRewards
 		0x6B19BB	useDialup
 		0x6B19BC	useIME
 		0x6B19C0	imeContext
 		0x6B19C8	netStartArray
 		0x6B19F8	class mmPlayerData MMCURRPLAYER
 		0x6B1CA0	class mmCityList * CityListPtr
 		0x6B1CA8	class mmVehList * VehicleListPtr
 		0x6B1CD0	public: static int mmRecord::SizeOf
 		0x6B1CD4	public: static int mmPlayerRecord::SizeOf
 		0x6B1CEC	class mmIODev * IODev
 		0x6B1CF0	class mmInput * GameInputPtr
 		0x6B1D24	Buffer
 		0x6B1D64	hInstance
 		0x6B1DC0	string_buffer
 		0x6B2DC0	string_index
 		0x6B2E10	class aiMap AIMAP
 		0x6B2FFC	private: static short aiTrafficLightSet::ObjCount
 		0x6B3004	private: static int aiPedAudio::s_iFemaleFileNum
 		0x6B3014	private: static char * aiPedAudio::s_CSVCatString
 		0x6B3020	private: static int aiPedAudio::s_iMaleFileNum
 		0x6B31AC	public: static class aiVehicleManager * aiVehicleManager::Instance
 		0x6B3968	class asNetwork NETMGR
 		0x6B4208	public: static bool zipFile::sm_LogOpen
 		0x6B46A8	private: static class memMemoryAllocator * memMemoryAllocator::Current
 		0x6B46AC	private: static class memMemoryAllocator * memMemoryAllocator::First
 		0x6B46BC	class gizSailboatMgr * SAILBOAT
 		0x6B4740	public: static class pedRagdollMgr * pedRagdollMgr::Instance
 		0x6B4778	Filename
 		0x6B4890	__osver
 		0x6B4894	_winver
 		0x6B4898	__winmajor
 		0x6B489C	__winminor
 		0x6B48A0	___argc
 		0x6B48A4	___argv
 		0x6B4900	lpFindFileData
 		0x6B4904	hFindFile
 		0x6B4920	lp
 		0x6B4968	TimeZoneInformation
 		0x6B4A64	Locale
 		0x6B4A74	CodePage
 		0x6B4AC4	lpTopLevelExceptionFilter
 		0x6B4B78	blendSet
 		0x6B4B9C	ltGlowTexture
 		0x6B4BA8	numActiveLights
 		0x6B4BC4	gfxViewportThing1
 		0x6B4BCC	gfxTextureRT
 		0x6B4BD0	gfxViewportThing2
 		0x6B4BEC	float _fCableCarUpdate
 		0x6B4C24	int audDebug
 		0x6B4C2C	class DirSnd * DSGlobalPtr
 		0x6B4C38	___sbh_sizeHeaderList
 		0x6B4C3C	___sbh_indGroupDefer
 		0x6B4C40	___sbh_pHeaderScan
 		0x6B4C44	___sbh_pHeaderDefer
 		0x6B4C48	___sbh_cntHeaderList
 		0x6B4C4C	___sbh_pHeaderList
 		0x6B4C50	__crtheap
 		0x6B4D60	uNumber
 		0x6B4F84	___mblcid
 		0x6B4FA0	__bufin
 		0x6B5FA0	__nstream
 		0x6B5FA4	__acmdln
 		0x6B5FA8	___env_initialized
 		0x6B5FAC	___mbctype_initialized
 		0x6B5FB0	___onexitend
 		0x6B5FB4	___onexitbegin
```