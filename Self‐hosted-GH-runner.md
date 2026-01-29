Accessing the self-hosted GH runner from your machine is possible via SSH connection as below:
1. `ssh <your LDAP username>@root@sj1010010249061.corp.adobe.com@sshp.wipc.adobe.com`
2. Enter your LDAP password
3. Approve your sign-in via the Okta app
4. Then you should see: 
<img width="590" height="1244" alt="Screenshot 2026-01-29 at 12 05 11" src="https://github.com/user-attachments/assets/3cba4bc4-670b-4ffe-9ec6-bd92f5d5ebb2" />

To perform any operation with the runner, you need to go to its path:
`cd actions-runner/`

To check the status of the service:
`sudo ./svc.sh status`

To start the service if it is down:
`sudo ./svc.sh start`