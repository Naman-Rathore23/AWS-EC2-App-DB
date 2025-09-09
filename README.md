# Project 5: Multiple EC2 Instances (App + DB)

## Objective
Deploy two EC2 instances: 
- **App Server (public subnet)** 
- **DB Server (private subnet)** 

Configure Security Groups so the App can connect to the DB securely.

---

## Steps
1. Create a VPC with at least 1 public subnet and 1 private subnet.
2. Launch **EC2-APP** in the public subnet (with internet access).
3. Launch **EC2-DB** in the private subnet (no public IP).
4. Configure Security Groups:
   - SG-APP → Allow HTTP/SSH from your IP
   - SG-DB → Allow traffic only from App SG
5. Test connection from EC2-APP to EC2-DB (ping / ssh etc).

---

## Screenshots
- App EC2 running in public subnet 

![](./AWS-EC2-App-DB/Screenshots/EC2-APP.png)

- DB EC2 running in private subnet 

![](./AWS-EC2-App-DB/Screenshots/EC2-DB.png)

- Security Group rules configuration 

![](./AWS-EC2-App-DB/Screenshots/SG-Rules.png)

- App successfully connecting to DB 

![](./AWS-EC2-App-DB/Screenshots/APP-To-DB-Connection.png)

- App successfully ping to DB

![](./AWS-EC2-App-DB/Screenshots/APP-To-DB-Ping.png)

---

## Key Learnings
- Deploying multi-tier architecture on AWS 
- Security Group to Security Group reference 
- Public vs Private subnet use case


