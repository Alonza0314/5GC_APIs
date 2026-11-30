# OpenAPI Descriptions of 3GPP 5G APIs (Release 19)

[![CircleCI](https://img.shields.io/circleci/build/gh/jdegre/5GC_APIs)](https://app.circleci.com/pipelines/github/jdegre/5GC_APIs?branch=Rel-19)

The files in this repository have been created by 3GPP, and the master source can be found in the [3GPP site](http://www.3gpp.org/DynaReport/29-series.htm) and the [3GPP Forge 5G_APIs repository](https://forge.3gpp.org/rep/all/5G_APIs/-/tree/REL-19), as part of the official 3GPP Technical Specifications.
```
© 2026, 3GPP Organizational Partners (ARIB, ATIS, CCSA, ETSI, TSDSI, TTA, TTC).
All rights reserved.
```
API version: **September 2026 (TSG#113)**<br/>
Release status: **Frozen** <sup>&#x1F512;</sup><br/>
Other releases: [Rel-18 (Frozen)](https://github.com/jdegre/5GC_APIs/tree/Rel-18), [Rel-17 (Frozen)](https://github.com/jdegre/5GC_APIs/tree/Rel-17), [Rel-16 (Frozen)](https://github.com/jdegre/5GC_APIs/tree/Rel-16), [Rel-15 (Frozen)](https://github.com/jdegre/5GC_APIs/tree/Rel-15)<br/>
- [Info about 3GPP Releases and their status](https://www.3gpp.org/specifications/67-releases)
<br/><br/>

## Tools
* [API Parser/Validator and Linter](https://jdegre.github.io/parser.html) 
* [Data Type Finder](https://jdegre.github.io/types.html)
* [API Versions Overview](https://jdegre.github.io/versions.html)
<br/><br/>

The links below will open the Swagger Editor (v3.6.23) and auto-load the OpenAPI YAML file of each Network Function (NF) API:
<br/>

<!-- APIs -->
## NRF (NF Repository Function)
* [NF Management](https://jdegre.github.io/loader.html?yaml=TS29510_Nnrf_NFManagement.yaml)
* [NF Discovery](https://jdegre.github.io/loader.html?yaml=TS29510_Nnrf_NFDiscovery.yaml)
* [Access Token (OAuth2)](https://jdegre.github.io/loader.html?yaml=TS29510_Nnrf_AccessToken.yaml)
* [Bootstrapping](https://jdegre.github.io/loader.html?yaml=TS29510_Nnrf_Bootstrapping.yaml)

## LMF (Location Management Function)
* [Location](https://jdegre.github.io/loader.html?yaml=TS29572_Nlmf_Location.yaml)
* [Broadcast](https://jdegre.github.io/loader.html?yaml=TS29572_Nlmf_Broadcast.yaml)

## AMF (Access and Mobility Management Function)
* [Communication](https://jdegre.github.io/loader.html?yaml=TS29518_Namf_Communication.yaml)
* [Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29518_Namf_EventExposure.yaml)
* [Location](https://jdegre.github.io/loader.html?yaml=TS29518_Namf_Location.yaml)
* [MT](https://jdegre.github.io/loader.html?yaml=TS29518_Namf_MT.yaml)
* [MBS Communication](https://jdegre.github.io/loader.html?yaml=TS29518_Namf_MBSCommunication.yaml)
* [MBS Broadcast](https://jdegre.github.io/loader.html?yaml=TS29518_Namf_MBSBroadcast.yaml)

## SMF (Session Management Function)
* [PDU Session](https://jdegre.github.io/loader.html?yaml=TS29502_Nsmf_PDUSession.yaml)
* [Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29508_Nsmf_EventExposure.yaml)
* [NIDD (Non-IP Data Delivery)](https://jdegre.github.io/loader.html?yaml=TS29542_Nsmf_NIDD.yaml)

## MB-SMF (Multicast Broadcast Session Management Function)
* [MBS Session](https://jdegre.github.io/loader.html?yaml=TS29532_Nmbsmf_MBSSession.yaml)
* [MBS TMGI](https://jdegre.github.io/loader.html?yaml=TS29532_Nmbsmf_TMGI.yaml)

## MBSF (Multicast/Broadcast Service Function)
* [MBS User Service](https://jdegre.github.io/loader.html?yaml=TS29580_Nmbsf_MBSUserService.yaml)
* [MBS User Data Ingest Session](https://jdegre.github.io/loader.html?yaml=TS29580_Nmbsf_MBSUserDataIngestSession.yaml)

## MBSTF (Multicast/Broadcast Service Transport Function)
* [MBS Distribution Session](https://jdegre.github.io/loader.html?yaml=TS29581_Nmbstf_DistSession.yaml)

## MB (Multicast/Broadcast) User Services
* [MBS Service User Announcement](https://jdegre.github.io/loader.html?yaml=TS26517_MBSUserServiceAnnouncement.yaml)
* [MBS Object Manifest](https://jdegre.github.io/loader.html?yaml=TS26517_MBSObjectManifest.yaml)

## UDM (Unified Data Management)
* [Subscriber Data Management](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_SDM.yaml)
* [UE Context Management](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_UECM.yaml)
* [UE Authentication](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_UEAU.yaml)
* [Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_EE.yaml)
* [Parameter Provisioning](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_PP.yaml)
* [NIDD Authorization](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_NIDDAU.yaml)
* [MT](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_MT.yaml)
* [Service-Specific Authorization](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_SSAU.yaml)
* [RSDS (Report SM Delivery Status)](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_RSDS.yaml)
* [UEID (UE Identifier)](https://jdegre.github.io/loader.html?yaml=TS29503_Nudm_UEID.yaml)

## UDR (Unified Data Repository)
* [Data Repository](https://jdegre.github.io/loader.html?yaml=TS29504_Nudr_DR.yaml)
  * [Subscription Data](https://jdegre.github.io/loader.html?yaml=TS29505_Subscription_Data.yaml)
  * [Policy Data](https://jdegre.github.io/loader.html?yaml=TS29519_Policy_Data.yaml)
  * [Exposure Data](https://jdegre.github.io/loader.html?yaml=TS29519_Exposure_Data.yaml)
  * [Application Data](https://jdegre.github.io/loader.html?yaml=TS29519_Application_Data.yaml)
* [Group ID Map](https://jdegre.github.io/loader.html?yaml=TS29504_Nudr_GroupIDmap.yaml)

## UDSF (Unstructured Data Storage Function)
* [Data Repository](https://jdegre.github.io/loader.html?yaml=TS29598_Nudsf_DataRepository.yaml)
* [Timer](https://jdegre.github.io/loader.html?yaml=TS29598_Nudsf_Timer.yaml)

## AUSF (Authentication Server Function)
* [UE Authentication](https://jdegre.github.io/loader.html?yaml=TS29509_Nausf_UEAuthentication.yaml)
* [SoR (Steering of Roaming) Protection](https://jdegre.github.io/loader.html?yaml=TS29509_Nausf_SoRProtection.yaml)
* [UPU (UE Parameter Update) Protection](https://jdegre.github.io/loader.html?yaml=TS29509_Nausf_UPUProtection.yaml)

## NSSAAF (Network Slice Specific Authentication and Authorization Function)
* [NSSAA](https://jdegre.github.io/loader.html?yaml=TS29526_Nnssaaf_NSSAA.yaml)
* [AIW](https://jdegre.github.io/loader.html?yaml=TS29526_Nnssaaf_AIW.yaml)

## NSACF (Network Slice Admission Control Function)
* [NSAC](https://jdegre.github.io/loader.html?yaml=TS29536_Nnsacf_NSAC.yaml)
* [Slice Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29536_Nnsacf_SliceEventExposure.yaml)

## NSSF (Network Slice Selection Function)
* [NSSAI Availability](https://jdegre.github.io/loader.html?yaml=TS29531_Nnssf_NSSAIAvailability.yaml)
* [NS Selection](https://jdegre.github.io/loader.html?yaml=TS29531_Nnssf_NSSelection.yaml)

## SMSF (SMS Function)
* [SM Service](https://jdegre.github.io/loader.html?yaml=TS29540_Nsmsf_SMService.yaml)

## 5G-EIR (5G Equipment Identity Register)
* [Equipment Identity Check](https://jdegre.github.io/loader.html?yaml=TS29511_N5g-eir_EquipmentIdentityCheck.yaml)

## NEF (Network Exposure Function)
* [Packet Flow Description (PFD) Management](https://jdegre.github.io/loader.html?yaml=TS29551_Nnef_PFDmanagement.yaml)
* [Session Management (SM) Context](https://jdegre.github.io/loader.html?yaml=TS29541_Nnef_SMContext.yaml)
* [Short Message (SM) Service](https://jdegre.github.io/loader.html?yaml=TS29541_Nnef_SMService.yaml)
* [NEF Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_EventExposure.yaml)
* [Authentication](https://jdegre.github.io/loader.html?yaml=TS29256_Nnef_Authentication.yaml)
* [EAS Deployment](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_EASDeployment.yaml)
* [Traffic Influence Data](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_TrafficInfluenceData.yaml)
* [ECS Address](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_ECSAddress.yaml)
* [DNAI Mapping](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_DNAIMapping.yaml)
* [UE ID](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_UEId.yaml)

## PCF (Policy Control Function)
* [Policy Authorization](https://jdegre.github.io/loader.html?yaml=TS29514_Npcf_PolicyAuthorization.yaml)
* [Access and Mobility (AM) Policy Authorization](https://jdegre.github.io/loader.html?yaml=TS29534_Npcf_AMPolicyAuthorization.yaml)
* [Access and Mobility (AM) Policy Control](https://jdegre.github.io/loader.html?yaml=TS29507_Npcf_AMPolicyControl.yaml)
* [Session Management (SM) Policy Control](https://jdegre.github.io/loader.html?yaml=TS29512_Npcf_SMPolicyControl.yaml)
* [Background Data Transfer (BDT) Policy Control](https://jdegre.github.io/loader.html?yaml=TS29554_Npcf_BDTPolicyControl.yaml)
* [Policy Control Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29523_Npcf_EventExposure.yaml)
* [UE Policy Control](https://jdegre.github.io/loader.html?yaml=TS29525_Npcf_UEPolicyControl.yaml)
* [Multicast/Broadcast Policy Control](https://jdegre.github.io/loader.html?yaml=TS29537_Npcf_MBSPolicyControl.yaml)
* [Multicast/Broadcast Policy Authorization](https://jdegre.github.io/loader.html?yaml=TS29537_Npcf_MBSPolicyAuthorization.yaml)
* [Planned Data Transfer with QoS (PDTQ) Policy Control](https://jdegre.github.io/loader.html?yaml=TS29543_Npcf_PDTQPolicyControl.yaml)

## BSF (Binding Support Function)
* [Management](https://jdegre.github.io/loader.html?yaml=TS29521_Nbsf_Management.yaml)

## NWDAF (Network Data Analytics Function)
* [Events Subscription](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_EventsSubscription.yaml)
* [Analytics Info](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_AnalyticsInfo.yaml)
* [Data Management](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_DataManagement.yaml)
* [ML Model Provision](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_MLModelProvision.yaml)
* [ML Model Training](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_MLModelTraining.yaml)
* [ML Model Monitor](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_MLModelMonitor.yaml)
* [Roaming Data](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_RoamingData.yaml)
* [Roaming Analytics](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_RoamingAnalytics.yaml)

## UPF (User-Plane Function)
* [Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29564_Nupf_EventExposure.yaml)
* [Get UE Private IP Address and Identifiers](https://jdegre.github.io/loader.html?yaml=TS29564_Nupf_GetUEPrivateIPaddrAndIdentifiers.yaml)

## HSS (Home Subscriber Server)
* [UE Authentication](https://jdegre.github.io/loader.html?yaml=TS29563_Nhss_UEAU.yaml)
* [Subscriber Data Management](https://jdegre.github.io/loader.html?yaml=TS29563_Nhss_SDM.yaml)
* [UE Context Management](https://jdegre.github.io/loader.html?yaml=TS29563_Nhss_UECM.yaml)
* [Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29563_Nhss_EE.yaml)
* [IMS UE Authentication](https://jdegre.github.io/loader.html?yaml=TS29562_Nhss_imsUEAU.yaml)
* [IMS Subscriber Data Management](https://jdegre.github.io/loader.html?yaml=TS29562_Nhss_imsSDM.yaml)
* [IMS UE Context Management](https://jdegre.github.io/loader.html?yaml=TS29562_Nhss_imsUECM.yaml)
* [GBA Subscriber Data Management](https://jdegre.github.io/loader.html?yaml=TS29562_Nhss_gbaSDM.yaml)
* [GBA UE Authentication](https://jdegre.github.io/loader.html?yaml=TS29562_Nhss_gbaUEAU.yaml)

## GBA BSF (GBA Bootstrapping Server Function)
* [GBA Service](https://jdegre.github.io/loader.html?yaml=TS29309_Nbsp_GBA.yaml)

## SOR-AF (Steering of Roaming Application Function)
* [Steering of Roaming](https://jdegre.github.io/loader.html?yaml=TS29550_Nsoraf_SOR.yaml)

## SP-AF (Over-The-Air Function)
* [Secured Packet](https://jdegre.github.io/loader.html?yaml=TS29544_Nspaf_SecuredPacket.yaml)

## AF (Application Function)
* [Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29517_Naf_EventExposure.yaml)
* [ProSe](https://jdegre.github.io/loader.html?yaml=TS29557_Naf_ProSe.yaml)
* [Authentication](https://jdegre.github.io/loader.html?yaml=TS29255_Naf_Authentication.yaml)

## CHF (Charging Function)
* [Spending Limit Control](https://jdegre.github.io/loader.html?yaml=TS29594_Nchf_SpendingLimitControl.yaml)
* [Converged Charging](https://jdegre.github.io/loader.html?yaml=TS32291_Nchf_ConvergedCharging.yaml)
* [Offline-Only Charging](https://jdegre.github.io/loader.html?yaml=TS32291_Nchf_OfflineOnlyCharging.yaml)

## Common Data Types
* [Common Data](https://jdegre.github.io/loader.html?yaml=TS29571_CommonData.yaml)

## SEPP N32 APIs
* [Handshake (N32-c)](https://jdegre.github.io/loader.html?yaml=TS29573_N32_Handshake.yaml)
* [Forwarding (N32-f)](https://jdegre.github.io/loader.html?yaml=TS29573_JOSEProtectedMessageForwarding.yaml)
* [Telescopic FQDN Mapping](https://jdegre.github.io/loader.html?yaml=TS29573_SeppTelescopicFqdnMapping.yaml)

## UCMF (UE Radio Capability Management Function)
* [UE Radio Capability Management](https://jdegre.github.io/loader.html?yaml=TS29673_Nucmf_UERCM.yaml)
* [Provisioning](https://jdegre.github.io/loader.html?yaml=TS29675_Nucmf_Provisioning.yaml)

## MNPF (Mobile Number Portability Function)
* [Number Portability Status](https://jdegre.github.io/loader.html?yaml=TS29578_Nmnpf_NPStatus.yaml)

## GMLC (Gateway Mobile Location Center)
* [Location](https://jdegre.github.io/loader.html?yaml=TS29515_Ngmlc_Location.yaml)

## EASDF (Edge Application Server Discovery Function)
* [DNS Context](https://jdegre.github.io/loader.html?yaml=TS29556_Neasdf_DNSContext.yaml)
* [Baseline DNS Pattern](https://jdegre.github.io/loader.html?yaml=TS29556_Neasdf_BaselineDNSPattern.yaml)

## AAnF (AKMA Anchor Function)
* [AKMA Anchor Service](https://jdegre.github.io/loader.html?yaml=TS29535_Naanf_AKMA.yaml)

## 5G DDNMF (Inter-5G Direct Discovery Name Management Function)
* [Discovery](https://jdegre.github.io/loader.html?yaml=TS29555_N5g-ddnmf_Discovery.yaml)

## TSCTSF (Time Sensitive Communication and Time Synchronization Function)
* [Time Synchronization](https://jdegre.github.io/loader.html?yaml=TS29565_Ntsctsf_TimeSynchronization.yaml)
* [QoS and TSC Assistance](https://jdegre.github.io/loader.html?yaml=TS29565_Ntsctsf_QoSandTSCAssistance.yaml)
* [ASTI](https://jdegre.github.io/loader.html?yaml=TS29565_Ntsctsf_ASTI.yaml)

## ADRF (Analytics Data Repository Function)
* [Data Management](https://jdegre.github.io/loader.html?yaml=TS29575_Nadrf_DataManagement.yaml)
* [ML Model Management](https://jdegre.github.io/loader.html?yaml=TS29575_Nadrf_MLModelManagement.yaml)

## MFAF (Messaging Framework Adaptor Function)
* [3GPP DCCF Adaptor (3DA) Data Management](https://jdegre.github.io/loader.html?yaml=TS29576_Nmfaf_3daDataManagement.yaml)
* [3GPP Consumer Adaptor (3CA) Data Management](https://jdegre.github.io/loader.html?yaml=TS29576_Nmfaf_3caDataManagement.yaml)

## Data Collection Application Function
* [Common Data Types](https://jdegre.github.io/loader.html?yaml=TS26532_CommonData.yaml)
* [Application Service Provider provisioning (R1)](https://jdegre.github.io/loader.html?yaml=TS26532_Ndcaf_DataReportingProvisioning.yaml)
* [Data collection client configuration and reporting (R2, R3, R4)](https://jdegre.github.io/loader.html?yaml=TS26532_Ndcaf_DataReporting.yaml)

## DCCF (Data Collection Coordination Function)
* [Data Management](https://jdegre.github.io/loader.html?yaml=TS29574_Ndccf_DataManagement.yaml)
* [Context Management](https://jdegre.github.io/loader.html?yaml=TS29574_Ndccf_ContextManagement.yaml)

## IP-SM-GW (IP Short Message Gateway)
* [SM Service](https://jdegre.github.io/loader.html?yaml=TS29577_Nipsmgw_SMService.yaml)

## SMS Router
* [SM Service](https://jdegre.github.io/loader.html?yaml=TS29577_Nrouter_SMService.yaml)

## SMS-IWMSC (Interworking MSC for Short Message Service)
* [SM Service](https://jdegre.github.io/loader.html?yaml=TS29579_Niwmsc_SMService.yaml)

## PKMF (ProSe Key Management Service)
* [KeyRequest Service](https://jdegre.github.io/loader.html?yaml=TS29559_Npkmf_PKMFKeyRequest.yaml)
* [Resolve Remote User Id](https://jdegre.github.io/loader.html?yaml=TS29559_Npkmf_UserId.yaml)
* [Discovery](https://jdegre.github.io/loader.html?yaml=TS29559_Npkmf_Discovery.yaml)

## SLPKMF (SideLink Positioning Key Management Service)
* [KeyRequest Service](https://jdegre.github.io/loader.html?yaml=TS29586_Nslpkmf_SLPKMFKeyRequest.yaml)
* [Discovery](https://jdegre.github.io/loader.html?yaml=TS29586_Nslpkmf_Discovery.yaml)

## PANF (ProSe Anchor Function)
* [Prose Key Service](https://jdegre.github.io/loader.html?yaml=TS29553_Npanf_ProseKey.yaml)
* [Resolve Remote User Id](https://jdegre.github.io/loader.html?yaml=TS29553_Npanf_ResolveRemoteUserId.yaml)

## IMS AS (IP Multimedia Subsystem Application Server)
* [Session Event Control](https://jdegre.github.io/loader.html?yaml=TS29175_Nimsas_SessionEventControl.yaml)
* [Media Control](https://jdegre.github.io/loader.html?yaml=TS29175_Nimsas_MediaControl.yaml)

## MF (Media Function)
* [Media Resource Management Service](https://jdegre.github.io/loader.html?yaml=TS29176_Nmf_MRM.yaml)


# Northbound and Application Layer APIs

## Common API Framework (CAPIF)
* [Discover Service](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_Discover_Service_API.yaml)
* [Publish Service](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_Publish_Service_API.yaml)
* [Events](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_Events_API.yaml)
* [API Invoker Management](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_API_Invoker_Management_API.yaml)
* [Security](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_Security_API.yaml)
* [Access Control Policy](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_Access_Control_Policy_API.yaml)
* [Logging API Invocation](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_Logging_API_Invocation_API.yaml)
* [Auditing](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_Auditing_API.yaml)
* [AEF Authentication](https://jdegre.github.io/loader.html?yaml=TS29222_AEF_Security_API.yaml)
* [API Provider Management](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_API_Provider_Management_API.yaml)
* [Routing Information](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_Routing_Info_API.yaml)

## SCEF (Service Capability Exposure Function)
NOTE: These APIs are not part of the 5G Core Network; these APIs are exposed by the 4G SCEF to the SCS/AS
* [Event Monitoring](https://jdegre.github.io/loader.html?yaml=TS29122_MonitoringEvent.yaml)
* [Resource Management of Background Data Transfer (BDT)](https://jdegre.github.io/loader.html?yaml=TS29122_ResourceManagementOfBdt.yaml)
* [Chargeable Party](https://jdegre.github.io/loader.html?yaml=TS29122_ChargeableParty.yaml)
* [Non-IP Data Delivery (NIDD)](https://jdegre.github.io/loader.html?yaml=TS29122_NIDD.yaml)
* [Device Triggering](https://jdegre.github.io/loader.html?yaml=TS29122_DeviceTriggering.yaml)
* [Group Message Delivery via MBMS by MB2](https://jdegre.github.io/loader.html?yaml=TS29122_GMDviaMBMSbyMB2.yaml)
* [Group Message Delivery via MBMS by xMB](https://jdegre.github.io/loader.html?yaml=TS29122_GMDviaMBMSbyxMB.yaml)
* [Network Status Reporting](https://jdegre.github.io/loader.html?yaml=TS29122_ReportingNetworkStatus.yaml)
* [Communication Patterns (CP) Parameters Provisioning](https://jdegre.github.io/loader.html?yaml=TS29122_CpProvisioning.yaml)
* [Packet Flow Description (PFD) Management](https://jdegre.github.io/loader.html?yaml=TS29122_PfdManagement.yaml)
* [Enhanced Coverage Restriction Control](https://jdegre.github.io/loader.html?yaml=TS29122_ECRControl.yaml)
* [Network Parameter Configuration](https://jdegre.github.io/loader.html?yaml=TS29122_NpConfiguration.yaml)
* [Application Server (AS) Session with QoS](https://jdegre.github.io/loader.html?yaml=TS29122_AsSessionWithQoS.yaml)
* [MSISDN-less Mobile-Originated SMS](https://jdegre.github.io/loader.html?yaml=TS29122_MsisdnLessMoSms.yaml)
* [RACS (Radio Capability Signaling) Parameter Provisioning](https://jdegre.github.io/loader.html?yaml=TS29122_RacsParameterProvisioning.yaml)
* [Common Data](https://jdegre.github.io/loader.html?yaml=TS29122_CommonData.yaml)

## NEF (Network Exposure Function)
* [Traffic Influence](https://jdegre.github.io/loader.html?yaml=TS29522_TrafficInfluence.yaml)
* [NIDD Configuration Trigger](https://jdegre.github.io/loader.html?yaml=TS29522_NIDDConfigurationTrigger.yaml)
* [5G LAN Parameter Provision](https://jdegre.github.io/loader.html?yaml=TS29522_5GLANParameterProvision.yaml)
* [Applying BDT Policy](https://jdegre.github.io/loader.html?yaml=TS29522_ApplyingBdtPolicy.yaml)
* [IPTV Configuration](https://jdegre.github.io/loader.html?yaml=TS29522_IPTVConfiguration.yaml)
* [Analytics Exposure](https://jdegre.github.io/loader.html?yaml=TS29522_AnalyticsExposure.yaml)
* [LPI (Location Privacy Indicator) Parameter Provision](https://jdegre.github.io/loader.html?yaml=TS29522_LpiParameterProvision.yaml)
* [Service Parameter](https://jdegre.github.io/loader.html?yaml=TS29522_ServiceParameter.yaml)
* [ACS Parameter Provision](https://jdegre.github.io/loader.html?yaml=TS29522_ACSParameterProvision.yaml)
* [MO LCS Notify](https://jdegre.github.io/loader.html?yaml=TS29522_MoLcsNotify.yaml)
* [AKMA](https://jdegre.github.io/loader.html?yaml=TS29522_AKMA.yaml)
* [Time Sync Exposure](https://jdegre.github.io/loader.html?yaml=TS29522_TimeSyncExposure.yaml)
* [ECS Address Provision](https://jdegre.github.io/loader.html?yaml=TS29522_EcsAddressProvision.yaml)
* [AM Policy Authorization](https://jdegre.github.io/loader.html?yaml=TS29522_AmPolicyAuthorization.yaml)
* [AM Influence](https://jdegre.github.io/loader.html?yaml=TS29522_AMInfluence.yaml)
* [MBS TMGI](https://jdegre.github.io/loader.html?yaml=TS29522_MBSTMGI.yaml)
* [MBS Session](https://jdegre.github.io/loader.html?yaml=TS29522_MBSSession.yaml)
* [EAS Deployment](https://jdegre.github.io/loader.html?yaml=TS29522_EASDeployment.yaml)
* [ASTI](https://jdegre.github.io/loader.html?yaml=TS29522_ASTI.yaml)
* [Data Reporting](https://jdegre.github.io/loader.html?yaml=TS29522_DataReporting.yaml)
* [Data Reporting Provisioning](https://jdegre.github.io/loader.html?yaml=TS29522_DataReportingProvisioning.yaml)
* [UE Identifier](https://jdegre.github.io/loader.html?yaml=TS29522_UEId.yaml)
* [MBS User Service](https://jdegre.github.io/loader.html?yaml=TS29522_MBSUserService.yaml)
* [MBS User Data Ingest Session](https://jdegre.github.io/loader.html?yaml=TS29522_MBSUserDataIngestSession.yaml)
* [Media Streaming Event Exposure](https://jdegre.github.io/loader.html?yaml=TS29522_MSEventExposure.yaml)
* [MBS Group Message Delivery](https://jdegre.github.io/loader.html?yaml=TS29522_MBSGroupMsgDelivery.yaml)
* [DNAI Mapping](https://jdegre.github.io/loader.html?yaml=TS29522_DNAIMapping.yaml)
* [PDTQ Policy Negotiation](https://jdegre.github.io/loader.html?yaml=TS29522_PDTQPolicyNegotiation.yaml)
* [Member UE Selection Assistance](https://jdegre.github.io/loader.html?yaml=TS29522_MemberUESelectionAssistance.yaml)
* [Group Parameters Provisioning](https://jdegre.github.io/loader.html?yaml=TS29522_GroupParametersProvisioning.yaml)
* [Slice Parameters Provisioning](https://jdegre.github.io/loader.html?yaml=TS29522_SliceParamProvision.yaml)
* [UE Address](https://jdegre.github.io/loader.html?yaml=TS29522_UEAddress.yaml)
* [ECS Address](https://jdegre.github.io/loader.html?yaml=TS29522_ECSAddress.yaml)

## VAE (V2X Application Enabler)
* [V2X Message Delivery](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_MessageDelivery.yaml)
* [File Distribution](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_FileDistribution.yaml)
* [Application Requirement](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_ApplicationRequirement.yaml)
* [Dynamic Group](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_DynamicGroup.yaml)
* [Service Continuity](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_ServiceContinuity.yaml)
* [HD Map Dynamic Information](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_HDMapDynamicInfo.yaml)
* [Session Oriented Service](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_SessionOrientedService.yaml)
* [V2V Config Requirement](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_V2VConfigRequirement.yaml)
* [PC5 Provisioning Requirement](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_PC5ProvisioningRequirement.yaml)
* [Service And QoS Control Info](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_ServiceAndQoSControlInfo.yaml)
* [VRU Zone Management](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_VRUZoneManagement.yaml)
* [V2P Application Requirement](https://jdegre.github.io/loader.html?yaml=TS29486_VAE_V2PApplicationRequirement.yaml)

## SEAL (Service Enabler Architecture Layer)
* [Network Resource Adaptation](https://jdegre.github.io/loader.html?yaml=TS29549_SS_NetworkResourceAdaptation.yaml)
* [Network Resource Monitoring](https://jdegre.github.io/loader.html?yaml=TS29549_SS_NetworkResourceMonitoring.yaml)
* [Network Slice Adaptation (NSCE, TS 29.435)](https://jdegre.github.io/loader.html?yaml=TS29435_NSCE_NetworkSliceAdaptation.yaml)
* [User Profile Retrival](https://jdegre.github.io/loader.html?yaml=TS29549_SS_UserProfileRetrieval.yaml)
* [Events](https://jdegre.github.io/loader.html?yaml=TS29549_SS_Events.yaml)
* [Group Management](https://jdegre.github.io/loader.html?yaml=TS29549_SS_GroupManagement.yaml)
* [Location Reporting](https://jdegre.github.io/loader.html?yaml=TS29549_SS_LocationReporting.yaml)
* [Location Area Information Retrieval](https://jdegre.github.io/loader.html?yaml=TS29549_SS_LocationAreaInfoRetrieval.yaml)
* [Key Information Retrieval](https://jdegre.github.io/loader.html?yaml=TS29549_SS_KeyInfoRetrieval.yaml)
* [VAL Service Data Retrieval](https://jdegre.github.io/loader.html?yaml=TS29549_SS_VALServiceData.yaml)
* [VAL Service Area Configuration](https://jdegre.github.io/loader.html?yaml=TS29549_SS_VALServiceAreaConfiguration.yaml)
* [VAL service Parameter Provisioning](https://jdegre.github.io/loader.html?yaml=TS29549_SS_IdmParameterProvisioning.yaml)
* [SEALDD Data Transmission](https://jdegre.github.io/loader.html?yaml=TS29548_SDD_Transmission.yaml)
* [SEALDD Data Storage](https://jdegre.github.io/loader.html?yaml=TS29548_SDD_DataStorage.yaml)
* [SEALDD Context Relocation](https://jdegre.github.io/loader.html?yaml=TS29548_SDD_DDContext.yaml)
* [SEALDD Transmission Quality Measurement](https://jdegre.github.io/loader.html?yaml=TS29548_SDD_TransmissionQualityMeasurement.yaml)
* [SEALDD Policy Configuration](https://jdegre.github.io/loader.html?yaml=TS29548_SDD_PolicyConfiguration.yaml)
* [NSCE Server Policy Management](https://jdegre.github.io/loader.html?yaml=TS29435_NSCE_PolicyManagement.yaml)

## EDGEAPP (Enabling Edge Applications)
* [EAS Registration](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_EASRegistration.yaml)
* [UE Location](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_UELocation.yaml)
* [UE Identifier](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_UEIdentifier.yaml)
* [Application Client Information](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_AppClientInformation.yaml)
* [ACR Management Event](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_ACRManagementEvent.yaml)
* [Session with QoS](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_SessionWithQoS.yaml)
* [EEC Context Relocation](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_EECContextRelocation.yaml)
* [EEL Managed ACR](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_EELManagedACR.yaml)
* [ACR Status Update](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_ACRStatusUpdate.yaml)
* [EES Registration](https://jdegre.github.io/loader.html?yaml=TS29558_Eecs_EESRegistration.yaml)
* [Target EES Discovery](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_TargetEESDiscovery.yaml)
* [EEC Registration](https://jdegre.github.io/loader.html?yaml=TS24558_Eees_EECRegistration.yaml)
* [ECS Service Provisioning](https://jdegre.github.io/loader.html?yaml=TS24558_Eecs_ServiceProvisioning.yaml)
* [EAS Discovery](https://jdegre.github.io/loader.html?yaml=TS24558_Eees_EASDiscovery.yaml)
* [EES ACR Events](https://jdegre.github.io/loader.html?yaml=TS24558_Eees_ACREvents.yaml)
* [EES App Context Relocation](https://jdegre.github.io/loader.html?yaml=TS24558_Eees_AppContextRelocation.yaml)
* [EES ACR Parameters Information](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_ACRParameterInformation.yaml)
* [EES Common EAS Announcement](https://jdegre.github.io/loader.html?yaml=TS29558_Eees_CommonEASAnnouncement.yaml)
* [CAS Selected EES](https://jdegre.github.io/loader.html?yaml=TS29558_Ecas_SelectedEES.yaml)

## UAS Application Enabler (UAE) Server
* [C2 Operation Mode Management](https://jdegre.github.io/loader.html?yaml=TS29257_UAE_C2OperationModeManagement.yaml)
* [Real-time UAV Status](https://jdegre.github.io/loader.html?yaml=TS29257_UAE_RealtimeUAVStatus.yaml)
* [USS Change Management](https://jdegre.github.io/loader.html?yaml=TS29257_UAE_ChangeUSSManagement.yaml)
* [DAA Support](https://jdegre.github.io/loader.html?yaml=TS29257_UAE_DAASupport.yaml)

## 5GMARCH (Enabling MSGin5G Service)
* [AS Registration](https://jdegre.github.io/loader.html?yaml=TS29538_MSGS_ASRegistration.yaml)
* [MSGin5G Server Message Delivery](https://jdegre.github.io/loader.html?yaml=TS29538_MSGS_MSGDelivery.yaml)
* [L3G Message Delivery](https://jdegre.github.io/loader.html?yaml=TS29538_MSGG_L3GDelivery.yaml)
* [N3G Message Delivery](https://jdegre.github.io/loader.html?yaml=TS29538_MSGG_N3GDelivery.yaml)
* [Broadcast Message Delivery](https://jdegre.github.io/loader.html?yaml=TS29538_MSGG_BGDelivery.yaml)

## PINAPP (Personal IoT Network Application)
* [PINServer PAS Registration](https://jdegre.github.io/loader.html?yaml=TS29583_PIN_ASRegistration.yaml)
* [PINServer Service Switch Information](https://jdegre.github.io/loader.html?yaml=TS29583_PIN_ASServiceSwitch.yaml)
* [PINServer Service Continuity Information](https://jdegre.github.io/loader.html?yaml=TS29583_PIN_ASServiceContinuity.yaml)

# 5G Media Streaming (5GMS) TS 26.512
Note: The APIs at reference points M1 and M5 are exposed by the 5GMS AF.

* [Common Data Types](https://jdegre.github.io/loader.html?yaml=TS26512_CommonData.yaml)

## Provisioning (M1)
* In Rel-19 the generic M1 provisioning APIs moved to TS 26.510 (`TS26510_Maf_Provisioning_*`); see [New APIs in Release 19](#new-apis-in-release-19).

## Media Session Handling (M5)
* [Dynamic Policies](https://jdegre.github.io/loader.html?yaml=TS26512_M5_DynamicPolicies.yaml)
* [Network Assistance](https://jdegre.github.io/loader.html?yaml=TS26512_M5_NetworkAssistance.yaml)

## Data Reporting
* [5GMS Client (R2)](https://jdegre.github.io/loader.html?yaml=TS26512_R2_DataReporting.yaml)
* [5GMS AS (R4)](https://jdegre.github.io/loader.html?yaml=TS26512_R4_DataReporting.yaml)

## Event Exposure
* [Data Collection AF (R5, R6)](https://jdegre.github.io/loader.html?yaml=TS26512_EventExposure.yaml)

# 3GPP SA5 models and MnS OpenAPI definitions

## Network Resource Models (NRM)
* [Generic NRM (TS 28.623)](https://jdegre.github.io/loader.html?yaml=TS28623_GenericNrm.yaml)
* [Common NRM definitions (TS 28.623)](https://jdegre.github.io/loader.html?yaml=TS28623_ComDefs.yaml)
* [Trace Control (TS 28.623)](https://jdegre.github.io/loader.html?yaml=TS28623_TraceControlNrm.yaml)
* [NR NRM (TS 28.541)](https://jdegre.github.io/loader.html?yaml=TS28541_NrNrm.yaml)
* [5GC NRM (TS 28.541)](https://jdegre.github.io/loader.html?yaml=TS28541_5GcNrm.yaml)
* [Slice NRM (TS 28.541)](https://jdegre.github.io/loader.html?yaml=TS28541_SliceNrm.yaml)
* [Communication Service Assurance NRM (TS 28.536)](https://jdegre.github.io/loader.html?yaml=TS28536_CoslaNrm.yaml)
* [MDA NRM (TS 28.104)](https://jdegre.github.io/loader.html?yaml=TS28104_MdaNrm.yaml)
* [MDA Report NRM (TS 28.104)](https://jdegre.github.io/loader.html?yaml=TS28104_MdaReport.yaml)
* [AI/ML NRM (TS 28.105)](https://jdegre.github.io/loader.html?yaml=TS28105_AiMlNrm.yaml)
* [Intent NRM (TS 28.312)](https://jdegre.github.io/loader.html?yaml=TS28312_IntentNrm.yaml)
* [Intent Expectations (TS 28.312)](https://jdegre.github.io/loader.html?yaml=TS28312_IntentExpectations.yaml)
* [Edge NRM (TS 28.538)](https://jdegre.github.io/loader.html?yaml=TS28538_EdgeNrm.yaml)
* [Self-configuration of RAN entities (TS 28.317)](https://jdegre.github.io/loader.html?yaml=TS28317_RanScNrm.yaml)

## Management Services (MnS)
* [Provisioning MnS (TS 28.532)](https://jdegre.github.io/loader.html?yaml=TS28532_ProvMnS.yaml)
* [Performance Measurement Job Control MnS (28.550)](https://jdegre.github.io/loader.html?yaml=TS28550_PerfMeasJobCtrlMnS.yaml)
* [File Data Reporting MnS (TS 28.532)](https://jdegre.github.io/loader.html?yaml=TS28532_FileDataReportingMnS.yaml)
* [Performance Threshold Monitoring MnS (TS 28.532)](https://jdegre.github.io/loader.html?yaml=TS28532_PerfMnS.yaml)
* [Heartbeat Notifications(TS 28.532)](https://jdegre.github.io/loader.html?yaml=TS28532_HeartbeatNtf.yaml)
* [Streaming Data Reporting MnS (TS 28.532)](https://jdegre.github.io/loader.html?yaml=TS28532_StreamingDataMnS.yaml)

# New APIs in Release 19
APIs introduced (or renamed) in Rel-19, grouped by specification.

## TS 24.283
* [LMS_Information](https://jdegre.github.io/loader.html?yaml=TS24283_Lms_Information.yaml)
* [LMS_Reporting](https://jdegre.github.io/loader.html?yaml=TS24283_Lms_Reporting.yaml)

## TS 24.549
* [ETC_Configuration](https://jdegre.github.io/loader.html?yaml=TS24549_ETC_Configuration.yaml)
* [NSCE_SliceInfo](https://jdegre.github.io/loader.html?yaml=TS24549_NSCE_SliceInfo.yaml)

## TS 24.550
* [SM Server Data Source Registration and Notification Service](https://jdegre.github.io/loader.html?yaml=TS24550_SS_SmDataSourceRegistration.yaml)

## TS 24.560
* [Aimlec_AIMLEClientParticipation](https://jdegre.github.io/loader.html?yaml=TS24560_Aimlec_AIMLEClientParticipation.yaml)
* [Aimlec_AIMLEClientServiceOperations](https://jdegre.github.io/loader.html?yaml=TS24560_Aimlec_AIMLEClientServiceOperations.yaml)
* [Aimlec_AimlTaskTransfer](https://jdegre.github.io/loader.html?yaml=TS24560_Aimlec_AimlTaskTransfer.yaml)
* [Aimlec_ClientDataProcessing](https://jdegre.github.io/loader.html?yaml=TS24560_Aimlec_ClientDataProcessing.yaml)
* [Aimlec_FLGroupIndication](https://jdegre.github.io/loader.html?yaml=TS24560_Aimlec_FLGroupIndication.yaml)
* [Aimlec_HFLTraining](https://jdegre.github.io/loader.html?yaml=TS24560_Aimlec_HFLTraining.yaml)
* [Aimlec_MLModTngCapEva](https://jdegre.github.io/loader.html?yaml=TS24560_Aimlec_MLModTngCapEva.yaml)
* [Aimles_AIMLEClientRegistration](https://jdegre.github.io/loader.html?yaml=TS24560_Aimles_AIMLEClientRegistration.yaml)
* [Aimles_AimlTaskTransfer](https://jdegre.github.io/loader.html?yaml=TS24560_Aimles_AimlTaskTransfer.yaml)
* [Aimles_SplitOpPipeline](https://jdegre.github.io/loader.html?yaml=TS24560_Aimles_SplitOpPipeline.yaml)
* [Aimles_UeTLModelSelectionAssistance](https://jdegre.github.io/loader.html?yaml=TS24560_Aimles_UeTLModelSelectionAssistance.yaml)

## TS 26.113
* [Maf_Provisioning (Real-Time media Communication)](https://jdegre.github.io/loader.html?yaml=TS26113_Maf_Provisioning.yaml)
* [Maf_SessionHandling (Real-Time media Communication)](https://jdegre.github.io/loader.html?yaml=TS26113_Maf_SessionHandling.yaml)

## TS 26.264
* [TS26264_CommonData](https://jdegre.github.io/loader.html?yaml=TS26264_CommonData.yaml)
* [Mbar_Management_Assets](https://jdegre.github.io/loader.html?yaml=TS26264_Mbar_Management_Assets.yaml)
* [Mbar_Management_AssociatedInformation](https://jdegre.github.io/loader.html?yaml=TS26264_Mbar_Management_AssociatedInformation.yaml)
* [Mbar_Management_AvatarRepresentations](https://jdegre.github.io/loader.html?yaml=TS26264_Mbar_Management_AvatarRepresentations.yaml)
* [Mbar_Management_Avatars](https://jdegre.github.io/loader.html?yaml=TS26264_Mbar_Management_Avatars.yaml)
* [Mbar_Management_Sessions](https://jdegre.github.io/loader.html?yaml=TS26264_Mbar_Management_Sessions.yaml)

## TS 26.510
* [Media Delivery: Common Data Types](https://jdegre.github.io/loader.html?yaml=TS26510_CommonData.yaml)
* [Maf_Provisioning_ConsumptionReporting](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_ConsumptionReporting.yaml)
* [Maf_Provisioning_ContentHosting](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_ContentHosting.yaml)
* [Maf_Provisioning_ContentPreparationTemplates](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_ContentPreparationTemplates.yaml)
* [Maf_Provisioning_ContentProtocols](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_ContentProtocols.yaml)
* [Maf_Provisioning_ContentPublishing](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_ContentPublishing.yaml)
* [Maf_Provisioning_EdgeResources](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_EdgeResources.yaml)
* [Maf_Provisioning_EventDataProcessing](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_EventDataProcessing.yaml)
* [Maf_Provisioning_MetricsReporting](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_MetricsReporting.yaml)
* [Maf_Provisioning_PolicyTemplates](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_PolicyTemplates.yaml)
* [Maf_Provisioning_ProvisioningSessions](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_ProvisioningSessions.yaml)
* [Maf_Provisioning_RealTimeCommunication](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_RealTimeCommunication.yaml)
* [Maf_Provisioning_ServerCertificates](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_Provisioning_ServerCertificates.yaml)
* [Maf_SessionHandling_ConsumptionReporting](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_SessionHandling_ConsumptionReporting.yaml)
* [Maf_SessionHandling_DynamicPolicy](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_SessionHandling_DynamicPolicy.yaml)
* [Maf_SessionHandling_MetricsReporting](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_SessionHandling_MetricsReporting.yaml)
* [Maf_SessionHandling_NetworkAssistance](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_SessionHandling_NetworkAssistance.yaml)
* [Maf_SessionHandling_ServiceAccessInformation](https://jdegre.github.io/loader.html?yaml=TS26510_Maf_SessionHandling_ServiceAccessInformation.yaml)
* [Media Delivery: Notifications](https://jdegre.github.io/loader.html?yaml=TS26510_Notifications.yaml)

## TS 26.512
* [5G Media Streaming: Client data syntax for QoE metrics reporting](https://jdegre.github.io/loader.html?yaml=TS26512_ClientData.yaml)
* [Maf_Provisioning (5G Media Streaming)](https://jdegre.github.io/loader.html?yaml=TS26512_Maf_Provisioning.yaml)
* [Maf_SessionHandling (5G Media Streaming)](https://jdegre.github.io/loader.html?yaml=TS26512_Maf_SessionHandling.yaml)
* [Mas_Configuration (5G Media Streaming)](https://jdegre.github.io/loader.html?yaml=TS26512_Mas_Configuration.yaml)
* [Mas_Configuration_ContentHosting](https://jdegre.github.io/loader.html?yaml=TS26512_Mas_Configuration_ContentHosting.yaml)
* [Mas_Configuration_ContentPreparationTemplates](https://jdegre.github.io/loader.html?yaml=TS26512_Mas_Configuration_ContentPreparationTemplates.yaml)
* [Mas_Configuration_ContentPublishing](https://jdegre.github.io/loader.html?yaml=TS26512_Mas_Configuration_ContentPublishing.yaml)
* [Mas_Configuration_ServerCertificates](https://jdegre.github.io/loader.html?yaml=TS26512_Mas_Configuration_ServerCertificates.yaml)

## TS 28.310
* [Energy Information NRM](https://jdegre.github.io/loader.html?yaml=TS28310_EnergyInformationNrm.yaml)

## TS 28.531
* [Network Slice Provisioning MnS](https://jdegre.github.io/loader.html?yaml=TS28531_NSProvMnS.yaml)
* [Network Slice Subnet Provisioning MnS](https://jdegre.github.io/loader.html?yaml=TS28531_NSSProvMnS.yaml)

## TS 28.561
* [NDT NRM](https://jdegre.github.io/loader.html?yaml=TS28561_NdtNrm.yaml)

## TS 28.567
* [CCL NRM](https://jdegre.github.io/loader.html?yaml=TS28567_CclNrm.yaml)

## TS 28.572
* [3GPP Plan Provisioning Management API](https://jdegre.github.io/loader.html?yaml=TS28572_PlanManagement.yaml)

## TS 28.623
* [External data management NRM](https://jdegre.github.io/loader.html?yaml=TS28623_ExternalDataMgmtNrm.yaml)
* [NRM Feautres](https://jdegre.github.io/loader.html?yaml=TS28623_FeatureNrm.yaml)

## TS 29.175
* [IMS AS ImsEventExposure Service](https://jdegre.github.io/loader.html?yaml=TS29175_Nimsas_ImsEE.yaml)
* [IMS AS ImsParameterProvision Service](https://jdegre.github.io/loader.html?yaml=TS29175_Nimsas_ImsParameterProvision.yaml)
* [IMS AS ImsSessionManagement Service](https://jdegre.github.io/loader.html?yaml=TS29175_Nimsas_ImsSessionManagement.yaml)

## TS 29.222
* [CAPIF_Open_Discover_Service_API](https://jdegre.github.io/loader.html?yaml=TS29222_CAPIF_Open_Discover_Service_API.yaml)

## TS 29.257
* [UAE Server Flight Path Monitoring Service](https://jdegre.github.io/loader.html?yaml=TS29257_UAE_FlightPathMonitoring.yaml)
* [UAE Server Flight Route Support Service](https://jdegre.github.io/loader.html?yaml=TS29257_UAE_FlightRouteSupport.yaml)
* [UAE Server NTZ Management Service](https://jdegre.github.io/loader.html?yaml=TS29257_UAE_NTZManagement.yaml)

## TS 29.369
* [Nadm_DM](https://jdegre.github.io/loader.html?yaml=TS29369_Nadm_DM.yaml)
* [Nadm_Sec](https://jdegre.github.io/loader.html?yaml=TS29369_Nadm_Sec.yaml)

## TS 29.392
* [MMTel_CallControl API](https://jdegre.github.io/loader.html?yaml=TS29392_MMTel_CallControl.yaml)
* [MMTel_CallEvent API](https://jdegre.github.io/loader.html?yaml=TS29392_MMTel_CallEvent.yaml)
* [MMTel_DCAppCall API](https://jdegre.github.io/loader.html?yaml=TS29392_MMTel_DCAppCall.yaml)
* [MMTel DC Application Management Service](https://jdegre.github.io/loader.html?yaml=TS29392_MMTel_DCAppManagement.yaml)

## TS 29.435
* [NSCE_ManagementServiceDiscovery](https://jdegre.github.io/loader.html?yaml=TS29435_NSCE_ManagementServiceDiscovery.yaml)
* [NSCE Server Network Slice LifeCycle Management](https://jdegre.github.io/loader.html?yaml=TS29435_NSCE_NetSliceLifeCycleMngt.yaml)
* [NSCE Server Edge Service Continuity Service](https://jdegre.github.io/loader.html?yaml=TS29435_NSCE_ServiceContinuity.yaml)
* [NSCE_Server Slice API Management Service](https://jdegre.github.io/loader.html?yaml=TS29435_NSCE_SliceApiManagement.yaml)

## TS 29.437
* [SAn Server Spatial Anchors Discovery Service](https://jdegre.github.io/loader.html?yaml=TS29437_SS_SAnDiscovery.yaml)
* [SAn Server Spatial Anchors Management Service](https://jdegre.github.io/loader.html?yaml=TS29437_SS_SAnManagement.yaml)
* [SAn Server Spatial Anchor Usage Service](https://jdegre.github.io/loader.html?yaml=TS29437_SS_SAnUsage.yaml)
* [SM Server SM Data Source Discovery](https://jdegre.github.io/loader.html?yaml=TS29437_SS_SmDataSourceDiscovery.yaml)
* [SM Server Spatial Maps and SMAS Discovery Service](https://jdegre.github.io/loader.html?yaml=TS29437_SS_SmDiscovery.yaml)
* [SM Server Spatial Map Localization](https://jdegre.github.io/loader.html?yaml=TS29437_SS_SmLocalization.yaml)
* [SM Server Spatial Map Management Service](https://jdegre.github.io/loader.html?yaml=TS29437_SS_SmManagement.yaml)
* [SMAS Registration Service](https://jdegre.github.io/loader.html?yaml=TS29437_SS_SmSmasRegistration.yaml)

## TS 29.482
* [AIMLES_AIMLEClientDiscovery](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_AIMLEClientDiscovery.yaml)
* [AIMLES_AIMLEClientSelection](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_AIMLEClientSelection.yaml)
* [AIMLE Service Operations Control and Management Service](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_AIMLEServiceOperationsManagement.yaml)
* [AIMLES_AssistedMLModelSelection](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_AssistedMLModelSelection.yaml)
* [AIMLE Context Transfer Service](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_ContextTransfer.yaml)
* [AIMLES Data Management Service](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_DataManagement.yaml)
* [AIMLES Federated Learning Member Group Support Service](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_FLMemberGroupSupport.yaml)
* [AIMLES_HierarchicalComputingAssist Service](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_HierarchicalComputingAssist.yaml)
* [AIMLE Machine Learning Model Performance Monitor Service](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_MLModelPerfMonitor.yaml)
* [AIMLES_MLModelRetrieval](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_MLModelRetrieval.yaml)
* [AIMLE ML Model Training API](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_MLModelTraining.yaml)
* [AIMLES_ML Model Update Request Service](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_MLModelUpdate.yaml)
* [AIMLES_SplitOpEvent](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_SplitOpEvent.yaml)
* [AIMLES_SplitOpNodeRegistration](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_SplitOpNodeRegistration.yaml)
* [AIMLE Transfer Learning Model Selection Assistance Service](https://jdegre.github.io/loader.html?yaml=TS29482_AIMLES_TLModelSelectionAssistance.yaml)
* [Machine Learning Federated Learning Events Service](https://jdegre.github.io/loader.html?yaml=TS29482_MLR_FLEvents.yaml)
* [AIMLE Repository Federated Member Service](https://jdegre.github.io/loader.html?yaml=TS29482_MLR_FLMember.yaml)
* [AIMLE Server ML Model Management](https://jdegre.github.io/loader.html?yaml=TS29482_MLR_MLModelManagement.yaml)
* [MLR_ModelInformationDiscovery](https://jdegre.github.io/loader.html?yaml=TS29482_MLR_ModelInformationDiscovery.yaml)

## TS 29.506
* [Unified Data Repository Service API file for Ambient IoT data](https://jdegre.github.io/loader.html?yaml=TS29506_Aiot_Data.yaml)

## TS 29.518
* [Namf_AIoT](https://jdegre.github.io/loader.html?yaml=TS29518_Namf_AIoT.yaml)

## TS 29.520
* [Nnwdaf_VFLInference](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_VFLInference.yaml)
* [Nnwdaf_VFLTraining](https://jdegre.github.io/loader.html?yaml=TS29520_Nnwdaf_VFLTraining.yaml)

## TS 29.522
* [3gpp-aiot](https://jdegre.github.io/loader.html?yaml=TS29522_AIoT.yaml)
* [3gpp-addr-pp](https://jdegre.github.io/loader.html?yaml=TS29522_AddressingParamProvision.yaml)
* [3gpp-caginfo-pp](https://jdegre.github.io/loader.html?yaml=TS29522_CagInfoParamProvision.yaml)
* [3gpp-ims-ee](https://jdegre.github.io/loader.html?yaml=TS29522_ImsEventExposure.yaml)
* [3gpp-ims-pp](https://jdegre.github.io/loader.html?yaml=TS29522_ImsParamProvision.yaml)
* [3gpp-ims-sm](https://jdegre.github.io/loader.html?yaml=TS29522_ImsSessionManagement.yaml)
* [3gpp-rslppi-pp](https://jdegre.github.io/loader.html?yaml=TS29522_RSLPPIParametersProvisioning.yaml)
* [3gpp-uav-fa](https://jdegre.github.io/loader.html?yaml=TS29522_UAVFlightAssistance.yaml)
* [3gpp-vfl-inference](https://jdegre.github.io/loader.html?yaml=TS29522_VFLInference.yaml)
* [3gpp-vfl-nf-discovery](https://jdegre.github.io/loader.html?yaml=TS29522_VFLNFDiscovery.yaml)
* [3gpp-vfl-training](https://jdegre.github.io/loader.html?yaml=TS29522_VFLTraining.yaml)

## TS 29.530
* [Naf_Inference](https://jdegre.github.io/loader.html?yaml=TS29530_Naf_Inference.yaml)
* [Naf_Training Service API](https://jdegre.github.io/loader.html?yaml=TS29530_Naf_Training.yaml)
* [Naf_VFLInference](https://jdegre.github.io/loader.html?yaml=TS29530_Naf_VFLInference.yaml)
* [Naf_VFLTraining Service API](https://jdegre.github.io/loader.html?yaml=TS29530_Naf_VFLTraining.yaml)

## TS 29.548
* [SEALDD Background Data Transfer Service](https://jdegre.github.io/loader.html?yaml=TS29548_SDD_BDT.yaml)

## TS 29.549
* [SS_ADAE_AIMLMemberCapabilityAnalytics](https://jdegre.github.io/loader.html?yaml=TS29549_SS_ADAE_AIMLMemberCapabilityAnalytics.yaml)
* [SS_ADAE_CollisionDetectionAnalytics](https://jdegre.github.io/loader.html?yaml=TS29549_SS_ADAE_CollisionDetectionAnalytics.yaml)
* [ADAE Data Network Energy Analytics](https://jdegre.github.io/loader.html?yaml=TS29549_SS_ADAE_DN_energy_analytics.yaml)
* [SS_ADAE_LocationRelatedUeGroupAnalytics](https://jdegre.github.io/loader.html?yaml=TS29549_SS_ADAE_LocationRelatedUeGroupAnalytics.yaml)
* [SS_ADAE_ServerToServerPerformanceAnalytics](https://jdegre.github.io/loader.html?yaml=TS29549_SS_ADAE_ServerToServerPerformanceAnalytics.yaml)
* [SS_ADAE_UeRatConnectivityAnalytics](https://jdegre.github.io/loader.html?yaml=TS29549_SS_ADAE_UeRatConnectivityAnalytics.yaml)
* [SS_ADCCF_DataCollection API](https://jdegre.github.io/loader.html?yaml=TS29549_SS_ADCCF_DataCollection.yaml)
* [SS_ASCAIInfoRetrieval](https://jdegre.github.io/loader.html?yaml=TS29549_SS_ASCAIInfoRetrieval.yaml)
* [LM Server Location Confirmation Service Management Service](https://jdegre.github.io/loader.html?yaml=TS29549_SS_ConfirmLocation.yaml)
* [DA Server digital asset Discovery Service](https://jdegre.github.io/loader.html?yaml=TS29549_SS_DADiscovery.yaml)
* [SS_DAMediaManagement](https://jdegre.github.io/loader.html?yaml=TS29549_SS_DAMediaManagement.yaml)
* [SS_DAProfileManagement](https://jdegre.github.io/loader.html?yaml=TS29549_SS_DAProfileManagement.yaml)
* [LM Server Location Tracing Configuration Management Service](https://jdegre.github.io/loader.html?yaml=TS29549_SS_LocationHistoryInfoEvent.yaml)
* [SS_SLPositioningManagement](https://jdegre.github.io/loader.html?yaml=TS29549_SS_SLPositioningManagement.yaml)

## TS 29.558
* [ACR Events Service](https://jdegre.github.io/loader.html?yaml=TS29558_Eecs_ACREvents.yaml)
* [ECS ECS Discovery Service](https://jdegre.github.io/loader.html?yaml=TS29558_Eecs_ECSDiscovery.yaml)
* [ECS Service Provisioning Service](https://jdegre.github.io/loader.html?yaml=TS29558_Eecs_ECSServiceProvisioning.yaml)

## TS 29.562
* [Nhss_imsEE](https://jdegre.github.io/loader.html?yaml=TS29562_Nhss_imsEE.yaml)

## TS 29.563
* [Nhss_PP](https://jdegre.github.io/loader.html?yaml=TS29563_Nhss_PP.yaml)

## TS 29.566
* [EIF Event Exposure Service](https://jdegre.github.io/loader.html?yaml=TS29566_Neif_EventExposure.yaml)

## TS 29.569
* [AIOTF Ambient IoT Service](https://jdegre.github.io/loader.html?yaml=TS29569_Naiotf_AIoT.yaml)

## TS 29.570
* [Nscp_EventExposure](https://jdegre.github.io/loader.html?yaml=TS29570_Nscp_EventExposure.yaml)

## TS 29.572
* [Nlmf_DataExposure](https://jdegre.github.io/loader.html?yaml=TS29572_Nlmf_DataExposure.yaml)

## TS 29.576
* [Nmfaf_ContextManagement](https://jdegre.github.io/loader.html?yaml=TS29576_Nmfaf_ContextManagement.yaml)

## TS 29.591
* [Nnef_Inference](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_Inference.yaml)
* [Nnef_Training](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_Training.yaml)
* [Nnef_VFLInference](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_VFLInference.yaml)
* [Nnef_VFLTraining](https://jdegre.github.io/loader.html?yaml=TS29591_Nnef_VFLTraining.yaml)
