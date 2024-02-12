The approach to the architecture of the project is Microservices (in the long run) even though it's more of Monolithic approach at the initial stages. For initial MVP scope, we only split the backend and frontend code into two separate repositories. We may end up with more repos upon the arrival of more features. For infrastructure, it was decided to use GitHub + Google Firebase (Cloud).
1. GitHub for repos.
1. GitHub Actions for CI/CD.
1. GitHub Projects and Issue for backlog.
1. Google Firebase for hosting.
1. Firebase Authentication for access.
See the below architecture for more details. 
Note: Google Firebase only supports Node.js for backend.
   
![image](https://github.com/atyrautechinvest/mektebim-kz-backend/assets/158255756/f90fd35f-25c5-484c-a0ab-37b8447fea64)
