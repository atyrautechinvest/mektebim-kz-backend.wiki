Welcome to **Mektebim.KZ's backend respository**. If you are here, it means you are interested in contributing to the project backend.
**Mektebim.KZ** is a community initiative spearheaded by **ATI** aimed at providing an alternative platform to Kundelik.KZ. The project's concept revolves around uniting tech enthusiasts to collaborate on creating a valuable asset for our community at no cost. The ultimate deliverable is a comprehensive web and mobile application accessible to teachers, parents, and students alike. If you're interested in contributing to this endeavor, your participation would be greatly appreciated.
Please, get familiarized with the Architecture & Infrastructure info below.

The approach to the architecture of the project is Microservices (in the long run) even though it's more of Monolithic approach at the initial stages. For initial MVP scope, we only split the backend and frontend code into two separate repositories. We may end up with more repos upon the arrival of more features. For infrastructure, it was decided to use **GitHub + Google Firebase (Cloud)**.
1. GitHub for repos.
1. GitHub Actions for CI/CD.
1. GitHub Projects and Issue for backlog.
1. Google Firebase for hosting.
1. Firebase Authentication for access.
See the below architecture for more details. 
Note: Google Firebase only supports Node.js for backend.
   
![image](https://github.com/atyrautechinvest/mektebim-kz-backend/assets/158255756/f90fd35f-25c5-484c-a0ab-37b8447fea64)