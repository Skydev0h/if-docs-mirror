---
id: 26510185034641
title: "List of Known Issues for Shardeum | Core and Shardeum | Ancillaries Audit Competitions"
source_url: "https://immunefisupport.zendesk.com/hc/en-us/articles/26510185034641"
category_id: 17636391158033
category: "Policies"
section_id: 34179626501393
section: "Per-Program Rules"
created_at: "2024-07-07T09:38:31Z"
updated_at: "2025-04-08T02:41:15Z"
captured_at: "2026-09-01T15:20:01.767Z"
content_sha256: "01f92e8577bb2e6f2784e6318845d17183eeade36cfd4541368ded71785b3ff5"
source_sha256: "9d768ec39a89c643626d780364ad1632f583eafed285ab941b1f4ef51ed30ba2"
draft: false
outdated: false
---

# List of Known Issues for Shardeum | Core and Shardeum | Ancillaries Audit Competitions

# Audit Competition Shardeum | Core Known Issues

### Improper Signature Verification in tryAppendMessage\(\) Leads to Forced Challenge Attack Vulnerability

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionConsensus.ts\#L2815 (link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionConsensus.ts\#L2815)

-  Summary: A vulnerability has been discovered within the Shardus Global network's tryAppendMessage function, where insufficient signature verification allows a malicious node to issue challenges duplicating those of a node with a lower \(and more favorable\) rank.

-  Details: Faulty Signature Verification: The tryAppendMessage function does not adequately verify the signatures on challenges, enabling a node to forge challenge messages without detection. Rank Impersonation: A malicious node within the execution group can exploit this flaw to send a challenge that appears to originate from a node with a lower rank, which typically carries greater influence or priority in consensus processes. Challenge Attack Potential: This vulnerability can be used to perform a "forcing challenge attack," whereby the attacker disrupts the consensus process by inserting illegitimate challenge messages, potentially leading to consensus failures or network disruption.

### Man-in-the-Middle Vulnerability in Validator Start-Up Sequence Due to Lack of Signature and Hash Verification

-  Link: https://github.com/shardeum/shardeum/blob/dev/src/index.ts\#L5747 (link: https://github.com/shardeum/shardeum/blob/dev/src/index.ts\#L5747)

-  Summary: A security vulnerability has been identified during the start-up process of validator nodes in a network where there is a reliance on potentially unverified data from archiver nodes. The process lacks essential checks for the archiver's signature and the integrity of the account data, which could be exploited through a Man-in-the-Middle \(MITM\) attack.

-  Details: Unverified Archiver Data: When a validator node starts, it loads network account data based on information retrieved from archiver nodes. This data includes critical network state information necessary for the validator to function properly. Signature Verification Absent: There is no mechanism in place to verify the authenticity of the data via digital signatures from archiver nodes, which means the validator node has no assurance that the data has not been tampered with en route. Account Hash Validation Missing: The hash of the loaded network account is not cross-checked against the actual account data received, leading to a scenario where the validator could be operating on incorrect or compromised state information. Communication Protocol Security Flaw: The start-up sequence for validator nodes currently uses HTTP, a non-secure protocol, compounding the risk of a MITM attack.

### Exploitation of Network Node Status Reporting Mechanism to Falsely Mark Nodes as Lost

-  Link: https://github.com/shardeum/shardus-core/blob/1808fe4601547a30974227a981feef1a7e48dbf5/src/p2p/Lost.ts\#L1278 (link: https://github.com/shardeum/shardus-core/blob/1808fe4601547a30974227a981feef1a7e48dbf5/src/p2p/Lost.ts\#L1278)

-  Summary: An attacker with control over two nodes within a network can exploit the node status reporting mechanism to falsely mark other nodes as "Lost". This manipulation is achieved through the coordinated actions of two malicious nodes operating as sender and checker.

-  Details: Malicious Node 1 \(Sender\): This node is responsible for initiating a "Lost-Down" status report. It is configured to act as the reporting node in the fabricated status message. Malicious Node 2 \(Checker\): Positioned close to the target node within the network topology, this node acts as the checker. It signs a crafted payload containing information such as cycle, status \(marked as "down"\), and the reporter's identity \(Malicious Node 1\). The target is selected as a node ID closest to Malicious Node 2 to legitimize the checker's role.

### Potential Denial of Service by Malicious Archivers with Unbound Subscriptions

-  Links: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Archivers.ts\#L1002 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Archivers.ts\#L1002), https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Archivers.ts\#L303 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Archivers.ts\#L303)

-  Summary: Multiple malicious archivers can potentially subscribe to all validator nodes effectively preventing legitimate archivers from subscribing and accessing data.

-  Details: Exploit Mechanism: The vulnerability arises when several malicious archivers simultaneously subscribe to all available validator nodes. Denial of Service: By monopolizing the connections to these validator nodes, malicious archivers can exclude legitimate archivers, causing a denial of service \(DoS\) to those needing to archive and access the shard's data for validation, backup, or analysis purposes.

### Deprecated packages and packages with vulns

-  Link: package.json

-  Summary: Repos in scope contain deprecated packages

-  Details: Repos in scope contain deprecated packages and packages with vulns

### Insecure Admission of Nodes in Debug Mode into Production Blockchain Network

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Join/routes.ts\#L60 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Join/routes.ts\#L60)

-  Summary: There is no mechanism to prevent a node in debug mode from joining the production network. This issue can expose the node and network to various security vulnerabilities inherent in debug configurations, which are intended only for development environments.

-  Details: Node Admission Process: During the node joining procedure, there is currently no effective mechanism to detect and prevent nodes operating in debug mode from joining the production network. Debug Mode Risks: Nodes running in debug mode often have less stringent security settings and may have features enabled that are beneficial for development but inappropriate for a secure production environment. These features could include verbose logging, test interfaces, or unsecured access points. Security Implications: The presence of nodes in debug mode within a production network can lead to increased risk of accidental data leaks, unauthorized access, and exploitation of the less secure features enabled on such nodes.

### Vulnerability in Handling 'Lost-Archiver-Down' and 'Lost-Archiver-up' Gossip Messages in validators

-  Links: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/LostArchivers/routes.ts\#L93 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/LostArchivers/routes.ts\#L93), https://github.com/shardeum/shardus-core/blob/dev/src/p2p/LostArchivers/routes.ts\#L34 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/LostArchivers/routes.ts\#L34)

-  Summary: A critical vulnerability has been identified in the handling of 'Lost-Archiver-Down' and 'Lost-Archiver-up' gossip messages within a network, allowing malicious nodes to falsely mark legitimate archivers as lost without proper verification of the message source or content.

-  Details: Improper Validation: Nodes fail to adequately verify the authenticity and accuracy of the investigateMsg within 'Lost-Archiver-Down' messages. This lack of validation allows malicious entities to craft and disseminate false down messages, leading to incorrect modifications in the status of archivers. Message Content and Sender Verification Issues: The vulnerability is exacerbated by the node’s inability to check if the sender, investigator, and the cycle information in the investigateMsg are legitimate and currently active within the network cycle. Manipulation of Archiver Status: Malicious nodes can exploit this flaw to insert non-existent or inactive archivers into the lost archiver list, further disrupting network operations.Same thing for Lost-Archiver-Up

### Inadequate Handling of Cross-Shard eth\_call Read Operations Leading to Potential Denial of Service

-  Link: https://github.com/shardeum/shardeum/blob/dev/src/index.ts\#L1573 (link: https://github.com/shardeum/shardeum/blob/dev/src/index.ts\#L1573)

-  Summary: A vulnerability has been identified in the handling of eth\_call read operations across multiple shards in the Shardeum blockchain implementation. This flaw arises due to the system not accounting for the increased computational and memory resources required for cross-shard data retrievals, potentially leading to inefficient resource use and Denial of Service \(DoS\).

-  Details: Functionality of eth\_call: The eth\_call method is widely used for read-only smart contract interactions on Ethereum and similar chains. These calls do not alter the blockchain state but simulate transactions to fetch data. Cost and Computation Misalignment: In Shardeum's implementation, the computational cost associated with pulling data from multiple shards is significantly higher than that for single-shard accesses. However, this increased cost is not reflected in the gas pricing, leading to a disparity in resource consumption. Potential for Resource Drain: Nodes tasked with handling these cross-shard read operations may expend excessive computational resources, potentially leading to resource exhaustion. This scenario is exacerbated when these nodes handle multiple such requests simultaneously. Scaling and Efficiency Issues: The current pricing model treats all eth\_call operations uniformly, regardless of their actual resource demands. This oversight can lead to scaling issues and decreased network efficiency, particularly under high load conditions.

### Vulnerability in Reward Claim Process Allows Reward Time Manipulation

-  Link: https://github.com/shardeum/shardeum/blob/dev/src/tx/claimReward.ts\#L25 (link: https://github.com/shardeum/shardeum/blob/dev/src/tx/claimReward.ts\#L25)

-  Summary: A vulnerability exists within the ClaimReward transaction process, which could allow an attacker to manipulate the reward time calculation for a node by submitting a transaction with an incorrect deactivatedNodeId. This can result in a reduction of the node's reward, potentially decreasing it by the equivalent of up to five cycles' worth of rewards.

-  Details: Manipulable Reward Calculation: The node reward time, which determines the amount of reward a node receives, is calculated based on the nodeDeactivatedTime provided in the ClaimReward transaction payload. This value is checked against the deactivatedNodeId, which should correspond to a node that has been removed or apoptosed within the last five cycles. Incorrect deactivatedNodeId Submission: An attacker can submit a ClaimReward transaction with a deactivatedNodeId that is incorrect or fraudulent, thereby altering the nodeDeactivatedTime and, as a result, the reward calculation. Premature Transaction Submission: The network employs an artificial delay in submitting the ClaimReward transaction to allow for synchronization among nodes. However, an attacker can exploit this window to submit a manipulated transaction earlier than other nodes, leading to an erroneous reward calculation.

### Defect in Reward Claim Mechanism Renders Rewards Unclaimable Post Transaction Expiry

-  Link: https://github.com/shardeum/shardeum/blob/dev/src/tx/claimReward.ts\#L25 (link: https://github.com/shardeum/shardeum/blob/dev/src/tx/claimReward.ts\#L25)

-  Summary: There exists a design flaw within the reward claim process of a blockchain network, rendering node operators unable to claim rewards after a five-cycle window following node removal or apoptosis, if the initial ClaimReward transaction fails or expires.

-  Details: Claim Reward Window: A fixed window is established where rewards for removed or apoptosed nodes must be claimed within five cycles of the node’s deactivation. Failure of Transaction Processing: If a ClaimReward transaction is not processed successfully within this window—due to failure, expiration, or other issues—it becomes impossible to claim the reward afterward due to stringent verification protocols.

### Vulnerability in Cycle Certificate Consensus Could Enable Malicious Nodes to Increase the Odds of Malicious Cycle Marker Winning

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/CycleCreator.ts\#L1065 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/CycleCreator.ts\#L1065)

-  Summary: A potential vulnerability has been identified in the cycle certificate validation process, which may allow malicious actors to unfairly add their cyclemarker to the cyclerecord by crafting a cycle certificate with a sum near the maximum node ID. Through a "proof of work" approach, a small group of malicious validators could exploit this flaw to influence the cycle-making process.

-  Details: Cycle Certificate Scoring: Candidates for the next cycle record are put through a hash function to created a cycle marker. This cycle marker is signed by the node that generated it to create a cycle certificate. The "score" of the cycle certificate is the 4 most significant bytes. The score of cycle certificates is used to determine the next cycle record for the network. Malicious Validator Coordination: It is hypothesized that coordination among at least three malicious validators could enable them to win the scoring for a cycle certificate by finding a sum that is near the upper limit for their node IDs. Crafted Sum Calculation: Malicious actors could perform a computationally intensive process—akin to proof of work—to calculate a cycle record that gives them an undue advantage in the cycle certificate generation process.

### Insufficient Input Validation in Validator's Contract/Call Endpoint Exposes Debug Functions to Abuse

-  Link: https://github.com/shardeum/shardeum/blob/dev/src/index.ts\#L1573 (link: https://github.com/shardeum/shardeum/blob/dev/src/index.ts\#L1573)

-  Summary: The contract/call endpoint in the Validator's interface lacks proper input validation and sanitization, allowing untrusted data from requests to be used in functions intended for debugging purposes. This could potentially be exploited by an attacker to manipulate the endpoint's behavior or cause unintended actions on the Validator.

-  Details: Insecure Endpoint Exposure: The contract/call endpoint of the Validator is currently exposed to receiving untrusted input without adequate type checking or data validation. Debug Function Vulnerability: The unvalidated input is passed to the trySpendServicePoints function, which is designated for debugging, indicating that critical controls may not be enforced as strictly as in production code paths. Data Validation Lapse: The data extracted from the request \(req\) object is not subjected to a rigorous validation or sanitization process, potentially allowing maliciously crafted input to influence the Validator's operations.

### Missing Validation of Cycle Data from Active Nodes in Shardeum Network

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Sync.ts\#L467 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Sync.ts\#L467), https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Sync.ts\#L426 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Sync.ts\#L426)

-  Summary: The getNewestCycle function within the Shardeum network retrieves cycle information from active nodes, but lacks a critical validation step to ensure the integrity of the returned cycle data. Given the significance of cycle data in transaction processing and consensus mechanisms, this oversight could lead to the acceptance and use of incorrect or maliciously manipulated cycle information, undermining network operations.

-  Details: Function Operation: The getNewestCycle function is designed to gather the current cycle data from the list of active nodes. This data is essential for the continuity and reliability of transaction processing within the network. Validation Oversight: In its current form, the function checks types, but does not perform any checks to verify the accuracy or authenticity of the cycle data received from active nodes. This lack of validation leaves a gap that could be exploited.

### Lack of Sender Verification in broadcast\_state Handler

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionQueue.ts\#L3889 (link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionQueue.ts\#L3889)

-  Summary: The broadcast\_state handler within a network's communication protocol currently lacks a crucial sender verification mechanism, exposing the network to potential security risks from unauthorized or malicious data transmissions.

-  Details: The broadcast\_state handler within a network's communication protocol currently lacks a crucial sender verification mechanism, exposing the network to potential security risks from unauthorized or malicious data transmissions. This vulnerability arises from the absence of consistency in applying the sender verification logic that is present in the tellCorrespondingNodes function. The sender in this handler is deterministic but the function makes no effort to verify the sender

### Insecure Determination of Transaction Type Based on Untrusted Data in isInternalTx\(tx\)

-  Link: https://github.com/shardeum/shardeum/blob/1985d2c626393902e6279c602e9042cd3c9a2184/src/setup/helpers.ts\#L37 (link: https://github.com/shardeum/shardeum/blob/1985d2c626393902e6279c602e9042cd3c9a2184/src/setup/helpers.ts\#L37)

-  Summary: The isInternalTx\(tx\) function, utilized across various network operations including the transaction injection endpoint, currently determines whether a transaction is internal based solely on data provided within the transaction itself. This approach allows external transactions to misrepresent themselves as internal, potentially bypassing network security mechanisms and being improperly processed or accepted by the network.

-  Details: Untrusted Transaction Data Usage: The function isInternalTx\(tx\) evaluates the nature of a transaction \(internal vs. external\) by analyzing parameters or flags set within the transaction, which can be manipulated by an external sender. Misclassification Risk: By relying on potentially tampered transaction data, there is a significant risk that external transactions could be incorrectly classified as internal. This misclassification could lead them to be processed differently, possibly evading checks that are specific to external transactions such as validation against current network states or the number of active nodes. Impact on Network Integrity: The improper handling and queuing of such transactions can lead to unauthorized transactions being performed within the while the network is unprepared to properly verify them

### Inadequate Challenge Creation Based on Account Hash Verification

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionConsensus.ts\#L2385 (link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionConsensus.ts\#L2385)

-  Summary: Nodes Fail to Produce Challenge if Account State in Query Does Not Match Local Data

-  Details: Conditional Challenge Mechanism: The mechanism for creating challenges is conditionally based solely on the match between 'before\_hashes' in a vote and the collected data. If these hashes do not match perfectly, no challenge is generated. Potential for Vote Manipulation: This condition creates a vulnerability where inaccurate or manipulated vote data might not be appropriately challenged if discrepancies in the data are minor or if manipulation is done in a manner that does not affect the hash comparison. Security Risk: The lack of a challenge in cases of minor discrepancies or subtle manipulations could lead to incorrect or fraudulent votes being accepted, which may compromise the integrity of the system's decision-making process.

### Potential Security Weakness in Lost Node Detection Routine Allowing Parasite Node Evasion

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Lost.ts\#L1179 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Lost.ts\#L1179)

-  Summary: A vulnerability exists within the lost node detection mechanism where the current implementation may allow parasite nodes to identify and subsequently evade detection checks. This is due to the predictable nature of the requests used for testing nodes suspected of being lost or unresponsive.

-  Details: When a node experiences a timeout on a request, the protocol waits for a cycle and then instructs a deterministic set of nodes to verify if the suspected node is lost.

- The nodes selected to perform the check do not directly check the suspected node. Instead, they pick a random node to conduct the verification. This randomness is intended to obscure the nature of the check, preventing the targeted node from discerning whether a request is a lost node check or regular network activity. The check is currently predictable/detectable

### Inconsistent Verification Logic in Handling Challenges and Confirmations

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionConsensus.ts\#L1351 (link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionConsensus.ts\#L1351)

-  Summary: A vulnerability has been identified in the handling of network responses in the Validator server under which challenges and confirmations are verified. The existing logic inconsistently applies verification checks, potentially leading to incorrect acceptance of network challenges or the inappropriate handling of confirmations, thereby compromising the integrity of network consensus. uniqueChallengesCount is incremented before a challenge is validated. Additionally, minRequiredChallenges is not checked when we received a confirmation but robustQuery returned challenge

-  Details: The challenge system is designed to require a minimum number of agreeing nodes from robust queries when dealing with challenges. However, this strict verification condition is not enforced when a confirmation is received, and a subsequent challenge is returned by the robust query. This inconsistency can lead to scenarios where challenges may be accepted without the necessary unanimous support, especially in the context of a forcing challenge attack.

### Vulnerability in Challenge System Allowing Impersonating Lower Ranked Node ID

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionConsensus.ts\#L694 (link: https://github.com/shardeum/shardus-core/blob/dev/src/state-manager/TransactionConsensus.ts\#L694)

-  Summary: A vulnerability has been identified in the handling of receipt overwriting within the spread\_appliedReceipt2 function of a network protocol. This flaw allows for the potential manipulation of sender and node\_id verification, enabling an attacker to achieve a lower rank undeservedly. The system fails to verify the node\_id associated with received receipts properly, which can be exploited to overwrite legitimate receipt data, compromising the integrity of the voting and confirmation/challenge process.

-  Details: The node id of the challenging node is not validated via signature verification in spread\_appliedReceipt2 in Shardus Core. The challenge system works by randomly assigning

### Inefficiencies and Potential DoS Vulnerability in Transaction Queue Management

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/shardus/index.ts\#L1488 (link: https://github.com/shardeum/shardus-core/blob/dev/src/shardus/index.ts\#L1488), https://github.com/shardeum/shardus-core/blob/0ebd24ca6b486f331038aa2877f74b780e1cf4c5/src/state-manager/TransactionQueue.ts\#L959 (link: https://github.com/shardeum/shardus-core/blob/0ebd24ca6b486f331038aa2877f74b780e1cf4c5/src/state-manager/TransactionQueue.ts\#L959)

-  Summary: The shardus.put\(\) transaction handling system introduces a new nonceQueue feature with issues that may impact the system's efficiency and security. These issues are inefficient duplicate search, and sorting mechanisms, and unnecessary preprocessing of transactions that may never be executed. These issues could allow an attacker to exploit the system, potentially leading to a Denial of Service \(DoS\) by clogging the transaction queue with non-executable transactions.

-  Details: Inefficient Duplicate Checking: The use of a linear search algorithm to identify duplicate transactions within the queue leads to performance inefficiencies, particularly as the queue size increases. Sorting Overhead per Insertion: The queue is sorted after each insertion, which can significantly degrade performance, especially when transactions are sent in an order that maximizes sorting complexity. Preprocessing of Non-Executable Transactions: The system preprocesses every transaction in the "future" queue using an Ethereum Virtual Machine \(EVM\) procedure \(preCrack\), even if there's a high probability these transactions will not be executed due to nonce gaps. This not only wastes computational resources but also increases the attack surface for DoS attacks.

### Inadequate Controls on Debug Transactions in Production Environments

-  Link: https://github.com/shardeum/shardeum/blob/34979bd985b29f6898c9b5f0ad05461e94148399/src/index.ts\#L3391 (link: https://github.com/shardeum/shardeum/blob/34979bd985b29f6898c9b5f0ad05461e94148399/src/index.ts\#L3391)

-  Summary: A vulnerability has been identified in the handling of debug transactions. The vulnerability arises due to the lack of sufficient restrictions on debug transactions, only checking a user-controled property for verification on if a transaction is permitted. Furthermore, these transactions are not adequately disabled or restricted in production environments, increasing the risk of misuse or accidental triggering.

-  Details: Debug Transaction Handling: The function isDebugTx, as defined in helpers.ts, determines if a transaction is a debug transaction based solely on the presence of the isDebugTx property. This property is user controled and can be easily spoofed. The debug transactions, which are ideally meant for development or testing environments, lack proper mechanisms to ensure they are disabled or flagged appropriately in production. This oversight could lead to security risks if debug functionalities are inadvertently or maliciously triggered in a live environment.

### Unrestricted Proxy Request Handling Allows Unauthorized Internal Requests Across Nodes

-  Link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Lost.ts\#L237 (link: https://github.com/shardeum/shardus-core/blob/dev/src/p2p/Lost.ts\#L237)

-  Summary: A significant security vulnerability has been identified within the proxy handler mechanism of a network system, which improperly allows any node within the network to send requests to a proxy internal endpoint without any route blacklisting. This flaw permits nodes to initiate proxy requests that cause other nodes to execute potentially unauthorized or harmful actions on their behalf, leading to possible network abuse or wrongful penalties.

-  Details: Lack of Route Blacklisting: The proxy handler does not implement any form of blacklisting for routes when processing requests. Consequently, any node can request any action from any other node, bypassing intended security controls and operational constraints. Proxy Request Exploitation: By exploiting this vulnerability, malicious nodes can trigger proxy requests with custom routes, leading to the execution of unintended or restricted actions. For example, a node could force another node to request sensitive or resource-intensive operations from other nodes, potentially leading to denial of service or data exposure. ProxyRequest Misuse: The ProxyRequest object, which includes a message, nodeId, and route, is used to dictate the actions of other nodes. Since there are no restrictions on the routes that can be specified, an attacker can manipulate the route to any value, such as get\_globalaccountreport, causing the target node to execute this action without proper authorization.

# Audit Competition Shardeum | Ancillaries Known Issues

### Critical Dependency on Archive Nodes for State Management and Data Retention

-  Link: https://github.com/shardeum/archive-server (link: https://github.com/shardeum/archive-server)

-  Summary: The architecture of Shardus places a disproportionate and critical dependency on archive nodes for being the ground truth of historical data. This design introduces significant risks related to the availability and integrity of historical data, making the network vulnerable to disruptions if archive nodes are compromised or exit the network.

-  Details: Unique Role of Archive Nodes: Unlike traditional EVM \(Ethereum Virtual Machine\) chains, in this sharded blockchain architecture, archive nodes bear the exclusive responsibility for storing complete historical data and performing state-changing computations. This condition arises due to the network's inability to regenerate or derive archived data from normal nodes. Irreplaceable Data Storage: The data held by archive nodes cannot be recreated or derived from other node types within the network, rendering the data irreplaceable and elevating the criticality of these nodes. Potential for Data Loss: Although the risk of data loss is mitigated by various external factors, the irreplaceable nature of the data stored in archive nodes makes any threat to their functionality or existence a severe concern.

### Missing Validation of Active Node List in Network Consensus Process

-  Link: https://github.com/shardeum/archive-server/blob/dev/src/NodeList.ts\#L348 (link: https://github.com/shardeum/archive-server/blob/dev/src/NodeList.ts\#L348)

-  Summary: A function responsible for allowing an archiver to fetch the list of active nodes from another archiver node does not include a validation mechanism. This deficiency can result in the adoption of incorrect or manipulated node lists during consensus operations, potentially undermining the integrity of network coordination.

-  Details: Lack of Verification: The function getActiveNodeListFromArchiver in archive-server retrieves an active node list via an HTTP request to an archiver node. The function assumes the response to be valid and does not perform any validation checks against the consensus state or other consensor nodes. Potential for Misuse: Without proper validation, there is a risk that an archiver could provide an inaccurate or deliberately falsified node list, leading to erroneous consensus calculations or allowing for malicious nodes to participate in the consensus process undetected. Risk of Coordination Failure: Utilizing an unverified node list may cause coordination issues among the consensor nodes.

### RPC Server Trusts Archiver Too Much When Retreiving Node List

-  Link: https://github.com/shardeum/json-rpc-server/blob/dev/src/utils.ts\#L111 (link: https://github.com/shardeum/json-rpc-server/blob/dev/src/utils.ts\#L111)

-  Summary: The RPC server will trust a node list retreived from a single archive server, allowing a single malicious archiver server to influcence RPC server behavior.

-  Details: The RPC server only queries a single archive node to get the current active node list. The RPC server should robust query multiple archive servers to determine a trustless node list.

### Exposure of Debug Endpoints in Production Mode Due to Lack of Mode-Specific Checks

-  Link: https://github.com/shardeum/json-rpc-server/blob/dev/src/api.ts (link: https://github.com/shardeum/json-rpc-server/blob/dev/src/api.ts)

-  Summary: The JSON RPC Server in use contains debug endpoints that are not disabled when the server operates in production mode. This oversight allows potentially sensitive endpoints to remain accessible, posing a significant security risk by providing unintended access to internal operations and sensitive information.

-  Details: Persistent Debug Endpoints: Debug endpoints, which are typically used during development for testing and diagnostics, are currently accessible regardless of the server's operational mode. This includes environments where enhanced security should be enforced, such as production. Lack of Operational Mode Checks: There is no existing mechanism to automatically disable these debug endpoints when the server transitions from a development to a production environment.

### Authenticated SQL Injection Vulnerability in JSON-RPC Server Debug Logging Feature

-  Link: https://github.com/shardeum/json-rpc-server/blob/bc3947f60079ab2c6af8c59e6681aba7cd711a45/src/routes/log.ts\#L58 (link: https://github.com/shardeum/json-rpc-server/blob/bc3947f60079ab2c6af8c59e6681aba7cd711a45/src/routes/log.ts\#L58)

-  Summary: A low-impact SQL injection vulnerability has been identified within the debug logging feature of a JSON-RPC server. This vulnerability allows authenticated users to execute arbitrary SQL commands, potentially leading to unauthorized database queries, including data retrieval or inducing delays through sleep commands.

-  Details: Affected Feature: The vulnerability is present in the debug logging functionality of the JSON-RPC server, which logs detailed transaction information for debugging purposes. Authentication Requirement: Exploitation of this vulnerability requires authentication, limiting potential attackers to those with valid access credentials to the JSON-RPC server. Potential Impact: Once authenticated, an attacker could inject SQL commands into the log entries. This could allow for unauthorized querying of database contents or the execution of commands that could degrade the performance of the database, such as prolonged sleep queries. Injection Vector: The SQL injection vulnerability stems from improper sanitization or escaping of user inputs that are logged by the debug feature of the JSON-RPC server.

### Lack of Validation in Data Received from Validators Leads to Potential Archiver Compromise

-  Link: https://github.com/shardeum/archive-server/blob/b1995a60e34fa66c753583517ad3dbc789affcc4/src/Data/Collector.ts\#L871 (link: https://github.com/shardeum/archive-server/blob/b1995a60e34fa66c753583517ad3dbc789affcc4/src/Data/Collector.ts\#L871)

-  Summary: A critical security vulnerability has been identified in the handling of data forwarded from validators to archivers within a network system. This vulnerability is due to the absence of adequate validation checks on the data structure and content, such as 'cycles', 'receipts', and 'accounts', which can be exploited to inject malicious data and potentially crash the archiver or compromise the integrity of the archiver database.

-  Details: Data Handling Flaw: Archivers automatically accept and process data sent from validators without sufficient validation checks to verify the integrity or structure of the data. This includes not checking for unexpected or additional keys within the data objects. Potential for Data Injection: The lack of strict data validation allows for the injection of malicious elements, such as SQL commands \(indicated by the inclusion of single quotes in data strings\), which could lead to unauthorized database manipulations or data corruption.
