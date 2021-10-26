## Federated Learning (AI-Vengers Assemble)


This document outlines the data and computational requirements for participating in the AI-Vengers Federated Learning effort. 

### Compute Requirements

1. Deep Learning Base AMI (Ubuntu 18.04)  
2. Test/Demo - t2.2xlarge   
3. 8 vCPU, 32GB memory, 100GB EBS disk, network performance “Moderate”   

### Data Requirements

Mandatory Fields:
self reported race
gender
age



Optional Fields:
scanner type
finding vs no finding



1. Chest X-rays with self reported race labels
0 - Black
1 - Asian 
2 - Hispanic (if reliable)
3 - White 
4 - indigenous populations 

pull analysis, FL in phases with different modalities
sample IRB - ask john 
code for preparing data for nvflare