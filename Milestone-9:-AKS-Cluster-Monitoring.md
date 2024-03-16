1. Enabled container insights for the AKS cluster. Firstly enabled managed identity on the cluster, then I gave the service principal the necessary permisions to access container insights.
2. Created Metrics explorer charts for avg node CPU usage, avg pod count, used disk percentage, and bytes read and written per second.
<img width="535" alt="Screenshot 2024-03-16 at 1 13 05 AM" src="https://github.com/Umi007/Azure-End-to-End-DevOps-CI-CD-Pipeline/assets/91334899/5245aa2d-8f74-49e7-b629-73549afd7e9d">
<img width="535" alt="Screenshot 2024-03-16 at 1 16 12 AM" src="https://github.com/Umi007/Azure-End-to-End-DevOps-CI-CD-Pipeline/assets/91334899/041ce8b2-caec-4268-92eb-b369d5229e8c">
<img width="535" alt="Screenshot 2024-03-16 at 1 16 37 AM" src="https://github.com/Umi007/Azure-End-to-End-DevOps-CI-CD-Pipeline/assets/91334899/7a8ecb29-c685-4fec-b8aa-3826502690f0">
<img width="535" alt="Screenshot 2024-03-16 at 1 16 51 AM" src="https://github.com/Umi007/Azure-End-to-End-DevOps-CI-CD-Pipeline/assets/91334899/d94fd437-3799-4422-a3e8-c6eb222b0e1c">
<img width="535" alt="Screenshot 2024-03-16 at 1 17 01 AM" src="https://github.com/Umi007/Azure-End-to-End-DevOps-CI-CD-Pipeline/assets/91334899/7a02b66d-e93a-4d91-84ab-676ad412b97e">


3. Configured log analytics for avg node CPU usage per minute(%), avg node memory usage per minute(%), pods counts with phase, find warning value within container logs, and monitor Kubernetes events.
4. Set up an alert rule to trigger an alarm when the used disk percentage in the KS cluster exceeds 90%. This alert checks every 5 minutes and has a loopback period of 15 minutes.
5. Modified CPU and memory alert rules to trigger when they exceed 80% instead of 90%.