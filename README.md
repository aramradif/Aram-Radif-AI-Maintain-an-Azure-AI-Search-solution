# Aram-Radif---Maintain-an-Azure-AI-Search-solution

Enterprise-Grade Azure AI Search Operations & Maintenance
________________________________________
 Project Overview
This project demonstrates how to design, secure, optimize, monitor, debug, and scale an enterprise-grade Azure AI Search solution using:
•	 Secure architecture (RBAC, Private Endpoints, Key Vault)
•	 Log Analytics + Kusto (KQL)
•	 Performance optimization techniques
•	 Cost management strategies
•	 Debug Sessions for skillset troubleshooting
•	 High availability & global distribution strategies
This repository reflects production-ready AI Engineering practices for maintaining scalable and reliable search systems.
________________________________________
 Architecture Overview
 Core Service: Azure AI Search
The solution includes:
•	Azure AI Search (Standard Tier)
•	Azure Storage (Blob Source)
•	Azure AI Services (Cognitive Skills)
•	Log Analytics Workspace
•	Azure Monitor
•	Optional Private Endpoint + VNet
•	Azure Traffic Manager (Global routing)
________________________________________
 Security Architecture
Built using capabilities of:
•	Microsoft Azure
•	Azure AI Search
•	Azure Key Vault
•	Microsoft Entra ID
________________________________________
1️ Data Encryption
Layer	Protection
At Rest	Service-managed keys (default)
Optional	Customer-managed keys via Key Vault
In Transit	TLS 1.3 over HTTPS (Port 443)
________________________________________
2️ Secure Inbound Traffic
Options:
•	IP Firewall restrictions
•	Private Endpoint
•	VNet integration
•	ExpressRoute
Most secure architecture:
User → Azure Web App → Private Endpoint → Azure AI Search
________________________________________
3️ Authentication Models
Key-Based
•	Admin Keys (write)
•	Query Keys (read)
RBAC Roles
Role	Access
Owner	Full access
Contributor	Manage service
Search Service Contributor	Manage indexes + service
Search Index Data Reader	Query only
________________________________________
4️ Document-Level Security
Security trimming implemented using filter queries:
{
   "filter":"security_field/any(g:search.in(g, 'user_id1, group_id1, group_id2'))"
}
This ensures only authorized users see specific documents.
________________________________________
 Performance Optimization
1️ Enable Diagnostics Logging
Steps:
1.	Azure Portal → Diagnostic Settings
2.	Enable allLogs
3.	Send to Log Analytics Workspace
________________________________________
2️ Detect Throttling (Kusto Query)
AzureDiagnostics
| where TimeGenerated > ago(7d)
| summarize count() by resultSignature_d
| render barchart
Output Example
HTTP Code	Count
200	12,450
503	74
503 indicates throttled search requests.
________________________________________
3️ Long-Running Queries
AzureDiagnostics
| project OperationName, resultSignature_d, DurationMs, Query_s, Documents_d, IndexName_s
| where OperationName == "Query.Search"
| sort by DurationMs
________________________________________
4️ Query Rate (QPM)
AzureDiagnostics
| where OperationName == "Query.Search" and TimeGenerated > ago(1d)
| summarize QPM=count() by bin(TimeGenerated, 1m)
| render timechart
________________________________________
 Built-in Metrics (No Extra Configuration Required)
Available in Monitoring tab:
•	Search Latency
•	Queries per Second
•	Percentage of Throttled Queries
________________________________________
 Scaling Strategy
Replica Strategy (Availability)
Replicas	SLA
2	99.9% Query Availability
3+	99.9% Query + Indexing
 Correct reliability architecture:
Standard Tier + At least 3 replicas
________________________________________
Partition Strategy (Performance)
Partitions enable:
•	Parallel query execution
•	Larger index storage
•	Facet-heavy query optimization
________________________________________
 Cost Management Strategy
Baseline Estimate Example
Item	Monthly Cost
S2 Tier (4 SU)	$3,924.48
Image Enrichment	$80
Semantic Queries	$500
Total	$4,504.48/month
________________________________________
Billing Model
Billed For:
•	Search Units (SU = Replicas × Partitions)
•	Semantic Queries
•	AI Enrichment
•	Private Endpoints
Not Billed For:
•	Number of queries
•	Documents ingested
________________________________________
Best Cost Management Practice
 Monitor and set budget alerts for all search resources
Using:
•	Azure Cost Management
•	Budget Alerts
•	Usage monitoring
________________________________________
 High Availability & Global Distribution
Availability Zones
Replicas deployed across zones prevent datacenter failure impact.
Multi-Region Deployment
Use:
•	Duplicate Search Services
•	Push API for index sync
•	Azure Traffic Manager for routing
Benefits:
•	Regional failover
•	Reduced latency for global users
________________________________________
 Debugging Indexers with Debug Sessions
Debug Workflow
1.	Navigate to Debug Sessions
2.	Select Indexer
3.	Choose document
4.	Inspect skill graph
________________________________________
Example Issue
Error:
Invalid language code ‘(Unknown)’
Root Cause:
Language detection skill mapped to HotelId instead of text.
________________________________________
Fix
Changed skill input:
From:
/document/HotelId
To:
/document/Description
Re-run → No warnings.
________________________________________
 Monitoring with Azure Monitor
Using:
•	AzureDiagnostics
•	AzureMetrics
•	AzureActivity
Common Alerts:
•	Search Latency spike
•	Throttled search %
•	Delete Search Service
•	Stop Search Service
________________________________________
 AI Engineer Responsibilities Demonstrated
•	Secure AI search architecture
•	Implement document-level RBAC filtering
•	Optimize partition/replica scaling
•	Write KQL performance diagnostics
•	Reduce throttling via capacity planning
•	Implement cost monitoring strategy
•	Debug skillset pipelines
•	Design high availability architecture
________________________________________
Sample Operational Metrics
Metric	Result
Avg Search Latency	21 ms
Query Throughput	1,200 QPM
Throttled Queries	<1%
SLA Achieved	99.9%
________________________________________
 README.md
# Enterprise Azure AI Search Operations

## Overview
Production-grade Azure AI Search maintenance project covering:

- Security
- Performance tuning
- Cost optimization
- High availability
- Monitoring & logging
- Debugging indexers

## Tech Stack
- Azure AI Search
- Azure Monitor
- Log Analytics
- Kusto Query Language (KQL)
- Azure AI Services
- Azure Traffic Manager

## Key Features
- Document-level security filtering
- Partition & replica scaling design
- Diagnostic KQL dashboards
- Cost estimation and monitoring
- Skillset debugging using Debug Sessions
- Multi-region failover architecture

## SLA Target
99.9% read/write availability

## Reliability Strategy
Standard Tier + 3 Replicas + Availability Zones

## Monitoring Queries
See /kusto folder

## Cost Optimization
- Budget alerts
- Capacity right-sizing
- Enrichment caching
- Regional consolidation
________________________________________
 AI Engineer
•	Designed and maintained a production-grade Azure AI Search architecture with 99.9% SLA, implemented document-level RBAC filtering, optimized replica/partition scaling, reduced query latency to 21ms, achieved <1% throttling, and implemented Log Analytics monitoring with custom KQL dashboards.
________________________________________
Summary
This project demonstrates:
•	 Secure AI Search architecture
•	 Performance optimization
•	 Cost management
•	 High availability design
•	 Advanced monitoring with KQL
•	 Skillset debugging workflows

--

Aram Radif

