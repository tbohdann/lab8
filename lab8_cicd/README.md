# Lab 8 — Jenkins CI/CD

Build and start:
```bash
docker build -t my-jenkins .
docker volume create jenkins_home
docker run -d --restart=unless-stopped -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home --name jenkins my-jenkins
```
Open http://localhost:8080. Initial password:
```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```
Push the project to GitHub/GitLab. In Jenkins create New Item → Pipeline → Pipeline script from SCM → Git; set repository URL, branch `main`, Script Path `Jenkinsfile`, then Build Now. Configure a webhook or Poll SCM to trigger builds automatically. A webhook requires Jenkins to be reachable from the Git hosting service.

Stages: Checkout → Install Dependencies → Lint → Test. Allure publishing and archiving run in `post { always { ... } }`.

The Pylint command suppresses convention/refactor and unused-argument messages required by Behave step signatures; other reported problems can fail the stage. Headless Chromium paths are configured through CHROME_BIN and CHROMEDRIVER.
