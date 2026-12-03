FROM jenkins/jenkins:lts-jdk21
USER root
RUN apt-get update && apt-get install -y --no-install-recommends python3 python3-pip python3-venv chromium chromium-driver curl tar && rm -rf /var/lib/apt/lists/*
ARG ALLURE_VERSION=2.46.2
RUN curl -fsSL -o /tmp/allure.tgz "https://github.com/allure-framework/allure2/releases/download/${ALLURE_VERSION}/allure-${ALLURE_VERSION}.tgz" && tar -xzf /tmp/allure.tgz -C /opt/ && ln -s /opt/allure-${ALLURE_VERSION}/bin/allure /usr/local/bin/allure && rm /tmp/allure.tgz
USER jenkins
RUN jenkins-plugin-cli --plugins "workflow-aggregator git allure-jenkins-plugin"
