# A Hierarchical, Resource-Aware Intrusion Detection and Prevention System for Distributed IoT Environments

## 1. Abstract

The increasing adoption of Internet of Things (IoT) devices has expanded the attack surface of modern networks. Many IoT deployments consist of inexpensive, resource-constrained devices that lack the computational resources required to host sophisticated security mechanisms. Furthermore, deploying dedicated intrusion detection and prevention appliances in small IoT environments can introduce considerable financial and operational overhead.

This project proposes the design and implementation of a hierarchical, resource-aware Intrusion Detection and Prevention System (IDPS) for distributed IoT environments. The proposed system uses inexpensive Raspberry Pi Zero W devices as local security nodes responsible for monitoring IoT network traffic, performing lightweight intrusion detection, generating security events, and executing locally applicable prevention policies. A centralized server acts as a first-class component of the architecture, providing advanced analysis, historical data management, cross-network threat correlation, distributed threat intelligence management, security policy coordination, and a centralized analyst interface.

The architecture supports two deployment configurations. In the first configuration, a Raspberry Pi Zero W operates as a network gateway through which IoT traffic is forwarded, allowing the system to monitor and potentially enforce policies directly on network traffic. In the second configuration, the Raspberry Pi Zero W operates as an independent device on an existing network, passively monitoring traffic without being placed in the communication path. Prevention in this configuration is achieved through supported network-management interfaces, such as router firewall or access-control mechanisms, where available.

The initial detection mechanism will rely entirely on signature-based, rule-based, and statistical techniques rather than machine learning. Particular attention will be given to resource-efficient, device-aware behavioural analysis using multiple statistical features and observation timescales. The central server will aggregate security observations from multiple independent IoT deployments and distribute validated threat intelligence between them. Raspberry Pi devices will communicate exclusively with the central server rather than communicating directly with one another.

The project will investigate the feasibility of providing effective, scalable, and affordable IoT network security using inexpensive edge hardware. Its experimental evaluation will examine detection effectiveness, false-positive rates, computational overhead, network performance, prevention latency, communication overhead, and the benefits of centralized cross-network threat intelligence.

---

## 2. Introduction and Motivation

IoT environments increasingly consist of heterogeneous devices, including sensors, actuators, cameras, smart appliances, and embedded controllers. Devices such as ESP32 microcontrollers are particularly attractive because of their low cost, relatively low power consumption, and support for wireless networking.

However, the resource constraints of these devices make implementing sophisticated security mechanisms directly on every endpoint impractical. Security solutions that require substantial memory, processing power, or additional hardware may be unsuitable for inexpensive IoT deployments.

Network-level intrusion detection provides an alternative. Rather than requiring every IoT device to independently perform security monitoring, a separate device can observe network communications and identify potentially malicious behaviour.

This project proposes using a Raspberry Pi Zero W as an inexpensive security node for an IoT network. Each security node monitors an individual IoT deployment and performs lightweight detection and prevention operations. Multiple Raspberry Pi Zero W devices can independently protect separate IoT networks while reporting their observations to a centralized server.

The central server is an essential part of the proposed system rather than merely an optional monitoring dashboard. It coordinates security operations across deployments, maintains historical observations, performs computationally intensive analysis, manages threat intelligence, and provides the primary interface through which security analysts interact with the system.

The architecture is intended to address several challenges:

1. **Deployment cost:** Providing network-level security without requiring expensive dedicated security appliances.
2. **Resource constraints:** Performing meaningful intrusion detection on inexpensive hardware with limited processing power and memory.
3. **Heterogeneous deployments:** Supporting IoT environments with different devices, network configurations, and traffic characteristics.
4. **Distributed security:** Enabling independent IoT deployments to benefit from security observations made elsewhere.
5. **Operational resilience:** Maintaining essential local detection and prevention capabilities when the central server is unavailable.
6. **Centralized management:** Providing analysts with a unified interface for monitoring and managing multiple IoT deployments.

An additional motivation is that IoT devices often exhibit relatively predictable communication patterns. For example, a temperature sensor might periodically communicate with an MQTT broker, while a smart switch might communicate only when an event occurs.

These behavioural characteristics provide opportunities for lightweight statistical anomaly detection. Deviations from established communication patterns may indicate compromised devices, unauthorized communication, reconnaissance activity, or other suspicious behaviour.

---

## 3. Problem Statement

Existing network security solutions can be unsuitable for small and inexpensive IoT environments because of their hardware requirements, deployment complexity, and operational costs.

Although lightweight intrusion detection mechanisms exist, deploying an effective system on highly constrained edge hardware introduces several challenges.

First, a Raspberry Pi Zero W has limited computational resources. Running comprehensive packet inspection, complex detection algorithms, extensive historical analysis, and centralized management services on the same device may result in unacceptable resource consumption.

Second, IoT devices exhibit heterogeneous and sometimes highly variable communication behaviour. Generic network-wide detection thresholds may produce false positives or fail to identify subtle deviations from individual device behaviour.

Third, independent IoT deployments generally lack a mechanism for sharing actionable security intelligence. An attack indicator discovered in one network could be useful to another network, but conventional isolated deployments do not automatically benefit from one another's observations.

Fourth, intrusion detection and intrusion prevention have different architectural requirements. A passive monitoring device can identify malicious activity but cannot necessarily block traffic without cooperation from the network infrastructure.

The central research problem is therefore:

**How can an affordable, resource-aware, hierarchical intrusion detection and prevention system be designed to protect heterogeneous IoT environments using inexpensive edge devices while leveraging centralized analysis and distributed threat intelligence to improve overall security?**

---

## 4. Research Objectives

The primary objective is to design, implement, and experimentally evaluate a hierarchical IoT intrusion detection and prevention system consisting of Raspberry Pi Zero W security nodes and a centralized management and analysis server.

The specific objectives are:

### 4.1. Low-cost edge security

Develop a lightweight security agent capable of monitoring IoT network communications and performing basic intrusion detection on a Raspberry Pi Zero W.

### 4.2. Dual deployment support

Support two deployment configurations:

- Raspberry Pi Zero W operating as an inline network gateway.
- Raspberry Pi Zero W operating as a separate device that passively monitors an existing network.

The detection engine should remain largely independent of the deployment configuration.

### 4.3. Resource-aware intrusion detection

Develop a lightweight, rule-based and statistical detection mechanism that considers multiple network characteristics and device-specific behavioural profiles.

### 4.4. Hierarchical processing

Distribute computational responsibilities between Raspberry Pi security nodes and the central server. Computationally intensive operations, historical analysis, and cross-network correlation should be delegated to the central server.

### 4.5. Distributed threat intelligence

Develop a centralized threat intelligence mechanism through which independent Raspberry Pi nodes can contribute security observations and receive validated threat intelligence.

Raspberry Pi nodes will communicate exclusively with the central server. The central server will coordinate all information exchange between deployments.

### 4.6. Intrusion prevention

Implement mechanisms for responding to detected threats through local firewall enforcement, traffic restrictions, router integration, and device isolation where supported.

### 4.7. Centralized security management

Develop an analyst-facing interface through which security personnel can monitor deployments, investigate alerts, manage detection policies, inspect threat intelligence, and initiate authorized prevention actions.

### 4.8. Experimental evaluation

Evaluate the system in terms of detection effectiveness, computational overhead, communication overhead, network performance, resilience, and the effectiveness of cross-network threat intelligence.

---

## 5. Proposed System Architecture

The proposed system follows a hierarchical architecture consisting of three logical layers:

1. IoT endpoint layer.
2. Edge security layer.
3. Central security management and analysis layer.

### 5.1. IoT Endpoint Layer

The IoT endpoint layer consists of ESP32-based devices and potentially other inexpensive IoT devices.

These devices communicate through existing Wi-Fi infrastructure.

Examples include:

- ESP32 sensors.
- ESP32-based actuators.
- MQTT clients.
- Smart switches.
- Environmental monitoring devices.
- Other Wi-Fi-connected IoT endpoints.

The endpoints are not required to execute the proposed security software. Security monitoring is performed externally by Raspberry Pi Zero W devices.

The architecture should support different endpoint types without requiring modifications to the detection engine for every device model.

### 5.2. Edge Security Layer

The edge security layer consists of one or more Raspberry Pi Zero W devices.

Each Raspberry Pi is responsible for monitoring and protecting an individual IoT network.

The architecture supports two deployment modes.

#### 5.2.1. Gateway Deployment Mode

In this configuration, the Raspberry Pi Zero W operates as an inline network gateway.

IoT devices communicate through the Raspberry Pi, which forwards traffic between the protected network and other networks.

The Raspberry Pi performs:

- Traffic collection.
- Packet and flow metadata extraction.
- Local signature matching.
- Statistical anomaly detection.
- Device behavioural profiling.
- Security event generation.
- Immediate prevention decisions.
- Local firewall enforcement.
- Communication with the central server.

Because the Raspberry Pi is positioned in the communication path, it can directly enforce network-level prevention policies using its forwarding and firewall capabilities.

For example, when suspicious traffic is detected from an IoT device, the Raspberry Pi can block the relevant connection, restrict traffic, or isolate the device.

The gateway configuration provides stronger enforcement capabilities because traffic must pass through the security node.

#### 5.2.2. Passive Monitoring Deployment Mode

In this configuration, the Raspberry Pi Zero W operates as a separate device connected to an existing IoT network.

The IoT devices continue communicating through their existing router. The Raspberry Pi observes network traffic without necessarily being positioned in the communication path.

Traffic visibility can be obtained through mechanisms such as:

- Router-supported packet mirroring.
- Wireless monitoring where technically feasible.
- Router-exported connection metadata.
- Other supported network telemetry mechanisms.

The Raspberry Pi performs the same general detection operations as in gateway mode:

- Traffic collection.
- Traffic metadata extraction.
- Rule-based detection.
- Statistical anomaly detection.
- Device profiling.
- Event generation.
- Threat intelligence processing.

However, prevention requires additional integration.

The Raspberry Pi may communicate with the router through an available management interface to request actions such as:

- Blocking a destination.
- Restricting an IoT device.
- Applying firewall rules.
- Rate-limiting suspicious traffic.
- Isolating a compromised endpoint.

The actual prevention capabilities depend on the router and its supported interfaces.

If the router does not provide suitable enforcement mechanisms, the Raspberry Pi can still provide intrusion detection and alerting, but cannot guarantee active network-level prevention.

#### 5.2.3. Deployment Independence

An important architectural requirement is that the detection engine should not depend on whether the Raspberry Pi operates as a gateway or passive monitoring device.

Both deployment configurations should use a common internal representation of observed traffic.

The architecture should separate:

- Traffic acquisition.
- Traffic normalization.
- Detection.
- Event generation.
- Prevention policy evaluation.
- Enforcement.

This separation allows different traffic acquisition and enforcement implementations to be used without substantially modifying the detection mechanism.

### 5.3. Central Security Management and Analysis Layer

The central server is a first-class component responsible for coordinating all Raspberry Pi security nodes.

It provides centralized storage, advanced analysis, cross-network correlation, threat intelligence management, policy distribution, and analyst interaction.

Its responsibilities include:

**Security event management**

- Receive events from Raspberry Pi nodes.
- Validate and normalize incoming events.
- Maintain historical security records.
- Track event status and severity.
- Correlate related events.

**Advanced analysis**

- Perform computationally intensive statistical analysis.
- Analyse long-term behavioural changes.
- Identify patterns across different IoT deployments.
- Correlate security events from multiple networks.
- Perform historical investigations.

**Threat intelligence management**

- Aggregate threat indicators from different deployments.
- Validate reported indicators.
- Maintain confidence and provenance information.
- Identify potentially shared attack campaigns.
- Distribute relevant intelligence to Raspberry Pi nodes.

**Policy management**

- Maintain centralized detection rules.
- Manage prevention policies.
- Distribute configuration updates.
- Track policy versions.
- Monitor enforcement results.

**Analyst interaction**

- Provide a centralized dashboard.
- Display network and device information.
- Present security alerts.
- Support event investigation.
- Allow authorized policy modifications.
- Enable manual prevention actions.

The central server does not need to be in the path of ordinary IoT network traffic. It operates as the centralized management and analysis plane.

---

## 6. Hierarchical Processing Model

A central architectural principle is the distribution of computational responsibilities between the Raspberry Pi Zero W and the central server.

The Raspberry Pi should perform operations that require immediate local responses or relatively little computational power.

The central server should perform operations that benefit from more substantial processing resources, historical data, and information collected from multiple deployments.

### 6.1. Raspberry Pi Responsibilities

The Raspberry Pi should perform:

1. Packet and flow collection.
2. Basic protocol identification.
3. Traffic metadata extraction.
4. Signature and rule matching.
5. Lightweight statistical calculations.
6. Device-specific behavioural profiling.
7. Multi-timescale anomaly detection.
8. Local anomaly scoring.
9. Security event generation.
10. Immediate prevention decisions.
11. Threat intelligence application.
12. Periodic reporting to the central server.

### 6.2. Central Server Responsibilities

The central server should perform:

1. Historical event storage.
2. Cross-network security event correlation.
3. Advanced behavioural analysis.
4. Long-term statistical analysis.
5. Global threat intelligence aggregation.
6. Threat indicator validation.
7. Detection rule management.
8. Centralized policy management.
9. Deployment monitoring.
10. Analyst-facing visualization.
11. Security reporting and investigation.

### 6.3. Delegation Mechanism

The architecture should distinguish between operations that must execute locally and operations that can be delegated.

For example, an immediate traffic flood should not require a round trip to the central server before local mitigation can begin.

However, determining whether similar traffic anomalies across several independent networks are associated with a broader attack campaign is more appropriately handled centrally.

The Raspberry Pi should report the relevant observations, allowing the central server to perform more extensive correlation.

The central server can then distribute the resulting intelligence or prevention recommendations to affected deployments.

### 6.4. Operation During Server Unavailability

Local security capabilities must not depend entirely on the availability of the central server.

When connectivity to the central server is lost, a Raspberry Pi should continue to:

- Collect traffic.
- Execute locally installed detection rules.
- Maintain behavioural profiles.
- Generate security events.
- Apply previously authorized local prevention policies.
- Queue events for subsequent transmission.

When connectivity is restored, the Raspberry Pi should synchronize outstanding events and receive updated intelligence and policies.

This provides a degree of operational resilience and avoids making the central server a single point of failure for immediate local protection.

---

## 7. Proposed Intrusion Detection Mechanism

The initial detection engine will be entirely rule-based and statistical.

Machine learning and deep learning are explicitly outside the scope of the initial implementation.

The proposed detection mechanism will combine signature-based detection, statistical anomaly detection, device-specific behavioural profiling, and multi-timescale observation.

### 7.1. Signature-Based Detection

Signature-based detection identifies known suspicious activity using predefined rules.

Potential detection categories include:

- Port scanning.
- Repeated connection attempts.
- Suspicious destination addresses.
- Unauthorized communication.
- Known malicious network indicators.
- Abnormal protocol usage.
- Suspicious DNS activity.

The signature engine should support configurable rules that can be updated centrally and distributed to Raspberry Pi nodes.

### 7.2. Statistical Anomaly Detection

Statistical detection identifies deviations from expected network behaviour.

Potential features include:

- Connection frequency.
- Packet frequency.
- Average packet size.
- Traffic volume.
- Number of unique destinations.
- Number of unique destination ports.
- DNS query frequency.
- Communication periodicity.
- Connection duration.
- Failed connection frequency.

The detection engine should use lightweight statistical methods that can execute efficiently on Raspberry Pi Zero W hardware.

Candidate techniques include:

**Moving averages**

Used to establish expected traffic levels over a specified observation window.

**Exponentially Weighted Moving Average (EWMA)**

Used to identify gradual changes and deviations in traffic behaviour.

**Z-scores**

Used to measure how far an observation deviates from an established statistical baseline.

**Median Absolute Deviation (MAD)**

Used as a robust alternative to standard deviation when traffic distributions contain outliers.

**Entropy-based analysis**

Used to measure changes in characteristics such as destination diversity or destination port distributions.

The suitability of these methods will be experimentally evaluated.

### 7.3. Device-Specific Behavioural Profiling

Rather than applying identical detection thresholds to every device, the system will maintain behavioural profiles for individual IoT endpoints.

For example, an ESP32 temperature sensor may normally communicate with a particular MQTT broker at regular intervals.

A different ESP32 operating as a camera may generate substantially more traffic.

Applying identical traffic thresholds to both devices could result in inaccurate detection.

Device-specific profiles can account for differences in normal communication behaviour.

A profile may contain:

- Known communication destinations.
- Common destination ports.
- Expected communication frequency.
- Typical traffic volume.
- Average packet size.
- DNS behaviour.
- Communication periodicity.
- Historical anomaly statistics.

Profiles can initially be created using a configurable learning period during which the system observes normal device behaviour.

The system should also support manual profile configuration.

An important research consideration is baseline adaptation. Automatically updating a profile without sufficient safeguards could cause malicious behaviour to become part of the accepted baseline.

The implementation should therefore distinguish between trusted baseline updates and suspicious observations.

### 7.4. Multi-Timescale Detection

A proposed research direction is to evaluate detection across multiple observation windows.

Different attacks exhibit different temporal characteristics.

For example:

- Short-term traffic spikes may indicate flooding.
- Repeated connection attempts may indicate scanning.
- Gradual increases in destination diversity may indicate suspicious reconnaissance.
- Persistent deviations may indicate compromised device behaviour.

The detection engine could use observation windows such as:

- 1 second.
- 10 seconds.
- 1 minute.
- 5 minutes.

These are initial experimental parameters, not fixed requirements.

Each observation window can produce individual anomaly scores.

Combining these scores may help detect attacks that would otherwise remain below the threshold of an individual detector.

### 7.5. Combined Anomaly Scoring

A potential detection mechanism is a weighted combination of normalized statistical anomaly scores.

Let:

S(d,t) = Σ wᵢ Aᵢ(d,t)

Where:

- d represents an IoT device.
- t represents an observation window.
- Aᵢ represents the normalized anomaly score of feature i.
- wᵢ represents the weight assigned to that feature.

The weights can be configured according to the device type and the relevance of each feature.

The resulting score can be compared against predefined thresholds.

For example:

- Low score: Normal behaviour.
- Moderate score: Warning.
- High score: Suspicious behaviour.
- Critical score: Potentially malicious behaviour requiring further investigation or mitigation.

The mechanism should be evaluated against simpler alternatives, such as independent static thresholds and individual statistical detectors.

The purpose of this comparison is to determine whether combining multiple features and timescales provides measurable improvements in detection effectiveness.

### 7.6. Detection Confidence and Explainability

Each detection event should include information explaining why it was generated.

Potential event fields include:

- Device identifier.
- Network identifier.
- Detection rule or statistical feature.
- Observed value.
- Expected value.
- Anomaly score.
- Severity.
- Timestamp.
- Relevant observation window.
- Supporting traffic metadata.

The objective is to avoid producing alerts that simply state that an anomaly occurred without providing useful evidence.

Explainability is particularly important because the system is intended to support security analysts.

---

## 8. Distributed Threat Intelligence

The distributed threat intelligence component is one of the main architectural features of the project.

Independent IoT deployments should be able to benefit from security observations made by other deployments.

Unlike federated learning, the initial system will not exchange trained model parameters or collaboratively train machine learning models.

Instead, Raspberry Pi nodes will report security observations to the central server, which will aggregate, validate, correlate, and distribute actionable threat intelligence.

### 8.1. Communication Architecture

Raspberry Pi nodes will communicate exclusively with the central server.

There will be no direct communication between Raspberry Pi nodes.

The central server acts as the coordination point for all intelligence exchange.

This architecture simplifies:

- Authentication.
- Authorization.
- Communication management.
- Threat intelligence validation.
- Audit logging.
- Deployment management.

### 8.2. Threat Intelligence Lifecycle

The proposed lifecycle consists of six stages.

**Stage 1: Local observation**

A Raspberry Pi detects suspicious activity within its IoT network.

**Stage 2: Event reporting**

The Raspberry Pi sends a security event to the central server.

The event includes relevant indicators and supporting metadata.

**Stage 3: Central aggregation**

The central server stores the event and compares it with observations from other deployments.

**Stage 4: Intelligence generation**

The central server determines whether the observation provides a reusable threat indicator or contributes to a broader threat pattern.

**Stage 5: Intelligence distribution**

Validated intelligence is distributed to relevant Raspberry Pi nodes.

**Stage 6: Local application**

Each Raspberry Pi evaluates received intelligence against its local traffic and security policies.

### 8.3. Threat Intelligence Categories

Potential intelligence records include:

- Suspicious IP addresses.
- Suspicious domain names.
- Known malicious destinations.
- Network attack signatures.
- Suspicious communication patterns.
- Known protocol abuse indicators.
- Indicators associated with compromised IoT devices.

The system should distinguish between directly observed indicators and conclusions inferred through cross-network correlation.

### 8.4. Threat Intelligence Confidence

A critical issue is the possibility of false or malicious intelligence being distributed throughout the system.

For example, a compromised Raspberry Pi might report legitimate destinations as malicious.

The central server should therefore maintain intelligence metadata such as:

- Originating deployment.
- Observation timestamp.
- Number of independent observations.
- Confidence score.
- Validation status.
- Indicator expiration time.
- Supporting evidence.
- Distribution history.

The central server should not automatically distribute every reported anomaly as a confirmed malicious indicator.

Different intelligence confidence levels should result in different handling policies.

For example, an unverified indicator may initially generate a local warning, whereas a sufficiently validated indicator may be eligible for automated blocking.

### 8.5. Cross-Network Threat Correlation

The central server can identify relationships between events originating from independent networks.

For example:

- Network A reports suspicious DNS activity.
- Network B reports communication with an unusual external destination.
- Network C reports similar connection patterns.

The server may identify common indicators or temporal relationships between these events.

This can reveal activity that would be difficult to identify from an individual deployment.

The effectiveness of cross-network correlation will be experimentally evaluated.

---

## 9. Intrusion Prevention Architecture

The system should support both automated and analyst-authorized prevention.

The prevention mechanism must account for the differences between gateway and passive-monitoring configurations.

### 9.1. Gateway-Based Prevention

In gateway mode, the Raspberry Pi can enforce policies directly using its firewall and packet-forwarding capabilities.

Potential actions include:

- Blocking connections.
- Restricting traffic.
- Rate limiting.
- Blocking suspicious destinations.
- Isolating compromised devices.
- Applying temporary firewall rules.

Linux nftables is a potential implementation technology.

### 9.2. Passive-Monitoring Prevention

In passive mode, the Raspberry Pi is not automatically capable of blocking traffic because it is not in the communication path.

Instead, it can interact with the existing router through supported management interfaces.

Potential actions include:

- Adding firewall rules.
- Applying access-control lists.
- Restricting device connectivity.
- Blocking external destinations.
- Triggering supported device isolation mechanisms.

The system should provide a clear distinction between detection capability and enforcement capability for each deployment.

### 9.3. Prevention Policies

Prevention policies should consider:

- Detection severity.
- Confidence.
- Type of detected activity.
- Device identity.
- Deployment configuration.
- Available enforcement capabilities.
- Potential impact on legitimate operations.

For safety, some actions should require analyst approval.

For example, automatically blocking a known malicious destination may be appropriate, whereas completely isolating an IoT device based on an uncertain anomaly may require manual confirmation.

### 9.4. Prevention Auditing

Every prevention action should be recorded centrally.

The record should include:

- Triggering event.
- Requested action.
- Executing Raspberry Pi.
- Enforcement mechanism.
- Timestamp.
- Result.
- Duration.
- Analyst authorization, if applicable.

This allows analysts to investigate false positives and determine whether the prevention mechanism behaved correctly.

---

## 10. Central Server Architecture

The central server is responsible for coordinating the entire deployment.

It should be designed as an independent application with clearly separated services.

### 10.1. Edge Communication Service

Responsible for communication with Raspberry Pi nodes.

Functions include:

- Node authentication.
- Event reception.
- Configuration delivery.
- Threat intelligence distribution.
- Heartbeat monitoring.
- Node status management.

### 10.2. Event Management Service

Responsible for processing and storing security events.

Functions include:

- Event validation.
- Event normalization.
- Deduplication.
- Severity management.
- Historical event storage.
- Event correlation.

### 10.3. Threat Intelligence Service

Responsible for maintaining the system's shared intelligence repository.

Functions include:

- Indicator aggregation.
- Indicator validation.
- Confidence management.
- Intelligence expiration.
- Cross-network correlation.
- Intelligence distribution.

### 10.4. Policy Management Service

Responsible for maintaining detection and prevention configurations.

Functions include:

- Detection rule management.
- Threshold configuration.
- Device profile configuration.
- Prevention policy management.
- Configuration versioning.
- Policy distribution.

### 10.5. Advanced Analysis Service

Responsible for computationally intensive operations that should not be performed on Raspberry Pi Zero W devices.

Potential operations include:

- Long-term behavioural trend analysis.
- Cross-network anomaly correlation.
- Historical event analysis.
- Statistical evaluation of detection performance.
- Identification of recurring attack patterns.

The initial implementation should remain rule-based and statistical. Advanced analysis does not imply that machine learning is required.

### 10.6. Analyst Interface

The central server will expose an interface through which analysts interact with the entire system.

The interface should support:

- Global deployment overview.
- Raspberry Pi node status.
- IoT device inventory.
- Security event investigation.
- Threat intelligence inspection.
- Detection rule configuration.
- Prevention policy management.
- Historical analytics.
- Manual mitigation actions.
- System audit logs.

---

## 11. Communication Protocols and Data Models

The communication architecture should support reliable, authenticated, and efficient communication between Raspberry Pi nodes and the central server.

### 11.1. Communication Model

A possible initial design is:

- HTTPS/REST for management operations, historical queries, and configuration.
- MQTT over TLS for asynchronous event reporting and intelligence distribution.

The final protocol selection should consider the resource constraints of Raspberry Pi Zero W hardware and the operational requirements of the central server.

All Raspberry Pi nodes should establish authenticated connections with the central server.

Mutual TLS is a potential approach for node authentication and transport security.

### 11.2. Security Event Format

A normalized event representation should be used across deployments.

A conceptual event structure could include:

```json
{
  "event_id": "event-001",
  "node_id": "edge-001",
  "network_id": "network-001",
  "device_id": "esp32-001",
  "timestamp": "2026-12-30T12:00:00Z",
  "event_type": "traffic_anomaly",
  "severity": "high",
  "detection_method": "statistical",
  "feature": "connection_frequency",
  "observed_value": 85,
  "expected_value": 6,
  "anomaly_score": 0.92,
  "description": "Unusual connection frequency detected"
}
```

The structure is illustrative. A production schema should define types, units, versioning, validation rules, and privacy requirements.

### 11.3. Threat Intelligence Format

Threat intelligence records should contain:

- Indicator identifier.
- Indicator type.
- Indicator value.
- Description.
- Confidence.
- Severity.
- Source deployment.
- Observation history.
- Validation status.
- Expiration timestamp.
- Recommended action.

The design could consider compatibility with STIX 2.1 for representing and exchanging threat intelligence.

However, a lightweight internal schema may be preferable for the initial implementation, with STIX compatibility introduced as an extension if useful.

### 11.4. Configuration Distribution

The central server should maintain versioned configurations for each Raspberry Pi.

Configuration updates may include:

- Detection rules.
- Statistical thresholds.
- Device profiles.
- Intelligence indicators.
- Prevention policies.

Raspberry Pi nodes should verify configuration versions and acknowledge successful updates.

The system should support rollback to previously valid configurations.

---

## 12. Security Considerations

Because the proposed system itself is a security infrastructure component, protecting its management and communication channels is essential.

The following security requirements should be considered.

### 12.1. Authentication

Each Raspberry Pi should have a unique identity and credentials.

A Raspberry Pi should not be able to impersonate another deployment.

### 12.2. Authorization

The central server should enforce role-based access control.

For example:

- Administrators can manage the system.
- Security analysts can investigate events.
- Operators can manage authorized prevention actions.
- Read-only users can inspect deployment information.

### 12.3. Communication Security

Communication between Raspberry Pi nodes and the central server should use authenticated encryption.

Sensitive configuration and prevention commands must not be accepted from unauthenticated sources.

### 12.4. Threat Intelligence Poisoning

The system should account for malicious or compromised edge nodes submitting false indicators.

Possible countermeasures include:

- Source reputation.
- Confidence thresholds.
- Independent corroboration.
- Indicator validation.
- Rate limits.
- Audit trails.
- Expiration policies.

### 12.5. Compromised Edge Nodes

A compromised Raspberry Pi should not automatically obtain unrestricted control over other deployments.

The central server should enforce deployment-level authorization and restrict the scope of intelligence and policy updates.

### 12.6. Analyst Interface Security

The analyst interface should implement authentication, authorization, secure session management, and audit logging.

Manual prevention commands should be protected against unauthorized execution.

### 12.7. Availability

The architecture should support temporary central server unavailability without disabling essential local detection capabilities.

The system should also account for communication failures, delayed event reporting, duplicate messages, and synchronization conflicts.

---

## 13. Proposed Implementation Technology

The following technologies are candidates rather than mandatory dependencies.

| Component | Candidate technology |
|---|---|
| Edge operating system | Raspberry Pi OS Lite |
| Packet collection | libpcap |
| Packet analysis | Custom lightweight collector |
| Detection engine | Python, with C or Rust for performance-critical components |
| Firewall enforcement | nftables |
| Traffic control | Linux tc |
| Router integration | Supported router APIs |
| Edge-server communication | MQTT over TLS and HTTPS |
| Central backend | Python FastAPI |
| Database | PostgreSQL |
| Event distribution | MQTT broker |
| Dashboard | React |
| Deployment | Docker on central server |
| Intelligence representation | Custom schema, potentially STIX 2.1 compatible |

The edge implementation should avoid unnecessary services and background processes.

Resource consumption should be measured throughout development.

---

## 14. Experimental Methodology

The system will be evaluated using a controlled IoT testbed consisting of ESP32 devices, Raspberry Pi Zero W security nodes, Wi-Fi infrastructure, and a central server.

The experimental methodology will compare the system under different deployment configurations and detection settings.

### 14.1. Experimental Testbed

The proposed testbed will include:

- Multiple ESP32 devices.
- At least one Raspberry Pi Zero W security node.
- An existing Wi-Fi router.
- A central server.
- Additional Raspberry Pi Zero W nodes for multi-network experiments.
- A traffic generation and attack simulation environment.

The ESP32 devices will generate representative IoT traffic, including periodic sensor reporting, MQTT communication, and other application-level traffic.

The Raspberry Pi nodes will be tested in both gateway and passive-monitoring configurations.

For passive monitoring, the testbed must provide a reliable traffic visibility mechanism, such as router-supported mirroring or an appropriate monitoring interface.

### 14.2. Attack Scenarios

The experimental evaluation will include controlled attacks and suspicious traffic patterns.

Potential scenarios include:

1. Port scanning.
2. Connection flooding.
3. Abnormal DNS activity.
4. Suspicious outbound communication.
5. Unauthorized MQTT activity.
6. Abnormal MQTT publishing frequency.
7. Device impersonation.
8. Unusual destination diversity.
9. Gradual behavioural deviations.
10. Traffic patterns associated with compromised IoT devices.

All attack experiments will be conducted within an isolated and authorized test environment.

### 14.3. Detection Mechanism Comparisons

The proposed detection mechanism should be compared against simpler alternatives.

Potential configurations include:

**Baseline A: Static thresholds**

Independent thresholds applied to selected traffic characteristics.

**Baseline B: Individual statistical detection**

Statistical anomaly detection applied independently to each traffic feature.

**Baseline C: Device-specific statistical detection**

Statistical detection using individual device behavioural profiles.

**Proposed mechanism: Combined multi-feature, multi-timescale detection**

A combination of device-specific behavioural profiling, multiple statistical features, and different observation windows.

This comparison will help determine whether the proposed mechanism offers measurable improvements over simpler techniques.

### 14.4. Hierarchical Processing Experiments

The following configurations should be evaluated:

- Local detection only.
- Local detection with central historical analysis.
- Local detection with central cross-network correlation.
- Local detection with distributed threat intelligence enabled.

The objective is to determine which capabilities benefit from centralization and what additional communication and processing costs are introduced.

### 14.5. Threat Intelligence Experiments

Multiple independent IoT networks will be configured to generate different attack observations.

The experiments will compare:

- Threat intelligence disabled.
- Threat intelligence enabled.
- Intelligence distributed immediately after validation.
- Intelligence distributed after multiple independent observations.

The evaluation should investigate whether previously observed attack indicators can improve detection in other networks.

It should also measure false intelligence propagation and the effect of confidence-based validation.

### 14.6. Resilience Experiments

The central server will be temporarily disconnected during selected experiments.

The Raspberry Pi nodes should continue local monitoring and detection.

The experiments will examine:

- Local detection continuity.
- Local prevention continuity.
- Event buffering.
- Recovery after reconnection.
- Intelligence synchronization.
- Configuration consistency.

---

## 15. Evaluation Metrics

The system will be evaluated using the following metrics.

### 15.1. Detection Effectiveness

**Detection rate / Recall**

The proportion of malicious events correctly detected.

**Precision**

The proportion of generated malicious alerts that correspond to actual malicious activity.

**False Positive Rate**

The proportion of legitimate observations incorrectly classified as malicious.

**F1-score**

The harmonic mean of precision and recall.

### 15.2. Performance

**Detection latency**

Time between the beginning of an attack and its detection.

**Prevention latency**

Time between the detection decision and successful enforcement.

**CPU utilization**

Processing overhead on Raspberry Pi Zero W.

**Memory consumption**

RAM usage during normal operation and attack scenarios.

**Network throughput**

The impact of the system on network communication, particularly in gateway mode.

**Packet loss**

The proportion of packets lost during traffic monitoring and forwarding.

### 15.3. Communication Overhead

Measure:

- Event reporting frequency.
- Bytes transmitted per node.
- Threat intelligence distribution volume.
- Configuration update overhead.
- Communication latency.
- Synchronization overhead.

### 15.4. Resource Consumption

Measure:

- Average CPU usage.
- Peak CPU usage.
- RAM consumption.
- Storage requirements.
- Energy consumption.

### 15.5. Central Server Performance

Evaluate:

- Number of simultaneously connected Raspberry Pi nodes.
- Event processing throughput.
- Event correlation latency.
- Threat intelligence distribution latency.
- Database storage requirements.
- Analyst interface responsiveness.

### 15.6. Cross-Network Intelligence Effectiveness

Measure whether intelligence sharing improves detection performance.

Potential measurements include:

- Detection latency reduction.
- Number of additional threats detected.
- Number of useful indicators shared.
- False intelligence rate.
- Intelligence validation time.

---

## 16. Research Questions

The project will investigate the following research questions.

**RQ1: Resource-constrained edge detection**

Can a Raspberry Pi Zero W perform effective rule-based and statistical intrusion detection for an ESP32-based IoT network while maintaining acceptable computational and network overhead?

**RQ2: Device-aware behavioural detection**

Does combining device-specific behavioural profiles with multiple statistical features and observation timescales improve detection effectiveness compared with conventional static-threshold detection?

**RQ3: Hierarchical security processing**

How effectively can security operations be distributed between resource-constrained Raspberry Pi nodes and a centralized server, and what are the associated performance and communication trade-offs?

**RQ4: Cross-network threat intelligence**

Does centralized threat intelligence sharing improve the ability of independent IoT deployments to identify previously observed threats?

**RQ5: Deployment configuration**

How do gateway-based and passive-monitoring configurations differ in detection visibility, prevention capabilities, resource consumption, and overall security effectiveness?

**RQ6: Operational resilience**

To what extent can local security capabilities be maintained during central server unavailability, and what synchronization challenges arise when connectivity is restored?

---

## 17. Expected Contributions

The expected contributions are as follows.

### 17.1. A Hierarchical IoT Security Architecture

A distributed architecture that combines inexpensive edge security nodes with a centralized security management and analysis platform.

The architecture supports both gateway-based and passive-monitoring deployments.

### 17.2. A Resource-Aware Detection Mechanism

A lightweight detection mechanism that combines device-specific behavioural profiles, statistical anomaly detection, and multiple observation timescales.

Its suitability for Raspberry Pi Zero W hardware will be experimentally evaluated.

### 17.3. Centralized Cross-Network Threat Intelligence

A threat intelligence framework that allows independent IoT deployments to contribute observations and benefit from validated indicators and security findings originating from other deployments.

### 17.4. A Dual-Mode Prevention Architecture

An intrusion prevention architecture that supports direct enforcement in gateway mode and router-mediated enforcement in passive-monitoring mode.

### 17.5. An Empirical Evaluation of Low-Cost IoT Security

A systematic evaluation of detection effectiveness, resource consumption, network performance, communication overhead, and the benefits of hierarchical processing and distributed threat intelligence.

---

## 18. Scope and Limitations

The initial project will focus on network-level security for Wi-Fi-connected IoT environments, particularly deployments consisting of ESP32 devices.

The following are within scope:

- Raspberry Pi Zero W edge security nodes.
- Gateway and passive-monitoring configurations.
- Rule-based detection.
- Statistical anomaly detection.
- Device-specific behavioural profiling.
- Multi-timescale detection.
- Centralized security management.
- Cross-network threat intelligence.
- Automated and analyst-authorized prevention.
- Experimental performance evaluation.

The following are outside the initial scope:

- Federated learning.
- Deep learning.
- Autonomous training of machine learning models.
- Comprehensive host-based intrusion detection.
- Firmware vulnerability analysis.
- Firmware-level malware detection.
- Full inspection of encrypted application payloads.
- Universal compatibility with every commercial router.
- Direct communication between Raspberry Pi security nodes.

Several limitations must be acknowledged.

First, passive monitoring depends on the available network infrastructure. A Raspberry Pi connected to an ordinary Wi-Fi network cannot necessarily observe unicast traffic exchanged between other wireless clients.

Second, passive-monitoring prevention depends on router capabilities. Not every router provides an API or management interface capable of implementing the required enforcement policies.

Third, encrypted traffic restricts payload inspection. The system will primarily rely on observable network metadata and supported protocol information.

Fourth, Raspberry Pi Zero W hardware imposes limits on packet processing, storage, and concurrent analysis. The implementation must carefully balance monitoring detail against resource consumption.

Fifth, behavioural baselines can be affected by legitimate changes in device operation. The detection mechanism must account for changing traffic patterns without inadvertently learning malicious behaviour as normal.

---

## 19. Proposed Development Phases

### Phase 1: Architecture and Testbed Development

- Finalize the hierarchical architecture.
- Configure ESP32 devices to generate representative IoT traffic.
- Set up the central server.
- Establish communication between Raspberry Pi nodes and the server.
- Implement node authentication and identification.
- Configure the gateway and passive-monitoring test environments.

**Deliverable:** A functional testbed with Raspberry Pi nodes reporting to a central server.

### Phase 2: Traffic Collection and Normalization

- Implement traffic collection.
- Extract packet and flow metadata.
- Identify network devices.
- Implement a normalized traffic representation.
- Measure collection overhead.
- Test traffic visibility in both deployment configurations.

**Deliverable:** A lightweight traffic collection and normalization subsystem.

### Phase 3: Intrusion Detection

- Implement signature-based detection.
- Implement statistical feature extraction.
- Develop device-specific behavioural profiles.
- Implement multi-timescale observation.
- Develop combined anomaly scoring.
- Implement event generation and local alerting.

**Deliverable:** A functional lightweight IDS operating on Raspberry Pi Zero W.

### Phase 4: Centralized Analysis and Management

- Implement event ingestion.
- Implement historical storage.
- Develop cross-network event correlation.
- Implement centralized policy management.
- Develop the analyst dashboard.
- Implement configuration distribution.

**Deliverable:** A centralized security management and analysis platform.

### Phase 5: Intrusion Prevention

- Implement gateway-based firewall enforcement.
- Investigate router integration for passive-monitoring deployments.
- Implement prevention policies.
- Add analyst authorization for sensitive actions.
- Implement enforcement auditing.

**Deliverable:** An integrated dual-mode IDS/IPS.

### Phase 6: Distributed Threat Intelligence

- Develop the intelligence data model.
- Implement indicator aggregation.
- Implement confidence and provenance management.
- Develop intelligence validation.
- Implement centralized intelligence distribution.
- Evaluate cross-network correlation.

**Deliverable:** A distributed threat intelligence mechanism coordinated entirely by the central server.

### Phase 7: Experimental Evaluation

- Conduct controlled attack experiments.
- Measure detection effectiveness.
- Evaluate false positives.
- Measure resource consumption.
- Compare detection mechanisms.
- Compare deployment configurations.
- Evaluate centralized processing.
- Evaluate threat intelligence sharing.
- Conduct resilience experiments.

**Deliverable:** Experimental results, performance analysis, and a research report.

---

## 20. Potential Future Extensions

Although these features are outside the initial implementation, the architecture should accommodate future development.

### 20.1. Federated Learning

The distributed threat intelligence mechanism could eventually be extended with federated learning.

Individual Raspberry Pi nodes could maintain local models while the central server coordinates model aggregation.

This would introduce additional research opportunities concerning communication overhead, non-IID traffic distributions, model poisoning, and resource-constrained federated learning.

### 20.2. Advanced Detection Mechanisms

Machine learning could be investigated as an optional detection extension.

The initial statistical detection engine would provide a baseline against which more computationally expensive approaches could be compared.

### 20.3. Additional IoT Platforms

The system could be extended beyond ESP32 devices to support other Wi-Fi-connected IoT platforms.

### 20.4. Additional Threat Intelligence Standards

Compatibility with established threat intelligence formats and sharing standards could improve interoperability with external security platforms.

### 20.5. Advanced Router Integration

Additional router-management integrations could improve prevention capabilities in passive-monitoring deployments.

### 20.6. Deployment Scaling

The central server could be evaluated with larger numbers of independent IoT networks to investigate event-processing scalability and intelligence distribution overhead.

---

## 21. Preliminary Research and Technical References

The following standards, datasets, and technical resources provide useful starting points for the project.

### IoT Security and Architecture

1. **NISTIR 8259A – IoT Device Cybersecurity Capability Core Baseline.** Provides a foundation for understanding IoT device cybersecurity capabilities.

2. **ETSI EN 303 645 – Cyber Security for Consumer Internet of Things.** Provides baseline security provisions for consumer IoT products.

3. **NIST SP 800-213 – IoT Device Cybersecurity Guidance for the Federal Government.** Provides guidance for establishing IoT device cybersecurity requirements.

### Intrusion Detection and Threat Intelligence

4. **NIST SP 800-94 – Guide to Intrusion Detection and Prevention Systems.** Provides background on IDS/IPS architectures and detection approaches.

5. **MITRE ATT&CK.** Useful for organizing attack scenarios and identifying relevant adversarial behaviours.

6. **STIX 2.1 and TAXII 2.1.** Relevant standards for representing and exchanging cyber threat intelligence.

### IoT Security Datasets

7. **TON_IoT Dataset.** Provides IoT and industrial IoT telemetry and network security data.

8. **CICIoT2023 Dataset.** Provides network traffic data for IoT intrusion detection research.

9. **N-BaIoT Dataset.** Provides data relevant to IoT botnet detection and behavioural analysis.

### Implementation Resources

10. **Linux nftables documentation.** Relevant to firewall enforcement in gateway deployments.

11. **libpcap documentation.** Relevant to network packet collection.

12. **Mosquitto documentation.** Relevant to MQTT-based communication between edge nodes and the central server.

13. **FastAPI documentation.** Relevant to implementing the centralized management API.

14. **PostgreSQL documentation.** Relevant to centralized event and intelligence storage.

---

## 22. Summary of the Proposed Architecture

The proposed system is a hierarchical IoT security platform built around inexpensive Raspberry Pi Zero W security nodes and a centralized server.

Each Raspberry Pi independently protects an IoT network, supporting either inline gateway operation or passive network monitoring.

The Raspberry Pi performs lightweight detection, behavioural profiling, local event generation, and applicable prevention operations.

The central server receives observations from all Raspberry Pi nodes, performs advanced analysis, maintains historical security information, correlates events across independent deployments, manages shared threat intelligence, distributes detection rules and prevention policies, and provides the primary interface for security analysts.

All Raspberry Pi nodes communicate with the central server. They do not communicate directly with one another.

The initial detection mechanism uses rule-based and statistical techniques, with particular emphasis on device-specific behavioural analysis and multi-timescale anomaly detection.

The research will investigate whether this architecture can provide meaningful network security at substantially lower deployment cost while maintaining acceptable detection effectiveness, computational overhead, and operational resilience.
