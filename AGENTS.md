# Agent guidance

- This is a legacy AWS CodeBuild/Tomcat Java 8 proof of concept. `buildspec.yml`, `Dockerfile`, and `HelloWorld.java` describe its build and container workflow.
- The buildspec logs in to ECR and may publish artifacts. Do not run CodeBuild, Docker, or registry commands without explicit approval.
- Java 8, Tomcat 7, and the old CodeBuild buildspec are legacy components. Do not upgrade them or change deployment behavior without an explicit request.
- No automated test suite is evident. For Java edits, compile only when a compatible JDK is available; do not push images or deploy.
