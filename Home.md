# Automating CI Workflows with GitHub Actions for C, Python, Java & Beyond
> This wiki is created as a hand-book for the workshop [Open Source India 2025 - Automating CI Workflows with GitHub Actions](https://www.opensourceindia.in/workshops-2025/workshop-automating-ci-workflows-with-github-actions-for-c-python-java-beyond/). And has all the steps required to setup GitHub Actions on your repository.

## DevOps
> DevOps is a set of practices that combines software development and IT operations. It aims to shorten the systems development life cycle and provide continuous delivery with high software quality. DevOps is complementary with Agile software development. Several DevOps aspects came from the Agile way of working.

<p align="center">
  <img src="https://images.viblo.asia/7dac2c97-77f2-4a2b-9bc2-5f015036ac59.png" alt="Devops" width="720">
  <br>
  <em>DevOps Cycle </em>
</p>

DevOps complements the Agile methodology, several aspects of DevOps come from the Agile way of working:
1. Start the sprint:
2. Plan: Plan and design the features that will evolve in the sprint
3. Code: functional coding/bug fix as planned above
4. Build: encapsulates the outputs of the coding process by building
5. Test: testing on a build in a development (dev) environment
6. Release (Integrate): after the build is in the dev pass environment, the release will be sent to the Operation team to build and test again
7. Deploy: deploy code to STG/PRD environments
8. Operate: maintain and operate the product
9. Monitor: measure and track products to get feedback for the sprint after the end of the sprint.
10. Start a new sprint...

## Continuous Integration (CI)
> Continuous Integration (CI) is a software development practice where developers frequently merge their code changes into a shared repository, triggering automated builds and tests to quickly detect and fix integration issues that break the existing functionality. This approach promotes early bug detection, improves code quality, and enables faster delivery of software by ensuring that new code integrates smoothly with the existing codebase. CI is a key component of modern DevOps workflows and is often paired with Continuous Delivery (CD) and deployment to streamline the entire development lifecycle.

#### Example of CI Workflow
1. Developers commit their code changes to a version control system like Git.
2. The CI pipeline is triggered, which fetches the changes and runs automated build and unit tests.
3. The server notifies the developers about the success or failure of the integration.

## Continuous Delivery (CD)
> Continuous Delivery (CD) is the practice of automating the release of validated code to a repository. It ensures that the code is always in a deployable state and can be released to production at any time. CD involves automated testing, integration, and deployment processes to minimize manual intervention and reduce the risk of errors.

#### Example of CD Workflow
1. After CI, the code is deployed to a staging environment where it undergoes further automated testing (e.g., integration testing, regression testing).
2. The code is then ready for deployment to the production environment.
3. The final deployment to production can be triggered manually by the developer or project lead.

## Continuous Deployment
> Continuous Deployment is an extension of continuous delivery, where the deployment to production is fully automated. This means that any code change that passes the automated tests is automatically deployed to production without any manual intervention. Continuous deployment relies heavily on well-designed test automation to ensure that the code is production-ready.

### Benefits of CI/CD
* Faster Release Cycles: CI/CD enables faster and more frequent releases, allowing organizations to deliver new features and updates to customers quickly.
* Improved Software Quality: Automated testing and integration help in detecting and fixing bugs early, resulting in higher software quality.
* Reduced Manual Effort: Automation reduces the need for manual intervention, freeing up developers to focus on more critical tasks.
* Increased Collaboration: CI/CD fosters collaboration between development and operations teams, leading to better communication and coordination.

### Common CI/CD Tools

There are various tools available for implementing CI/CD pipelines. Some popular ones include:
* Jenkins: An open-source automation server that can handle CI and CD tasks.
* GitLab: A web-based DevOps lifecycle tool that provides a Git repository manager, CI/CD pipeline, and more.

* CircleCI: A continuous integration and delivery platform that automates the build, test, and deployment process.

* Travis CI: A continuous integration service used to build and test software projects hosted on GitHub
<p align="center">
  <img src="https://www.mindbowser.com/wp-content/uploads/2023/10/Top-20-CICD-tools-you-should-consider-1-1024x916.jpg" alt="CICD tools" width="720">
  <br>
  <em>Figure 1: 20 Top CI/CD Tools </em>
</p>


> In conclusion, CI/CD is a crucial practice in modern software development that helps in automating and streamlining the integration, testing, and deployment processes. By adopting CI/CD, organizations can achieve faster release cycles, improved software quality, and increased collaboration between development and operations teams.



## What is GitHub and GitHub Actions ?
> The foundation of modern collaborative and automated software development
#### GitHub: The developer collaboration platform
> GitHub is a cloud-based platform for hosting and managing code repositories using Git, enabling version control, collaboration, and open-source innovation.
#### GitHub Actions: Built-in automation engine
> GitHub Actions is a CI/CD (Continuous Integration and Continuous Deployment) platform that automates workflows in response to events in a repository.
> It allows developers to build, test, and deploy code automatically.

<p align="center">
  <img src="https://miro.medium.com/v2/1*8Agtv-SaM-zw_GLzPI7p5w.png" alt="GitHub Workflow" width="720">
  <br>
  <em>Figure 2: GitHub Actions Workflow </em>
</p>


# References in this page:
* Content generated with [Microsoft Copilot](https://copilot.microsoft.com/)
* DevOps Cycle: [aithietke.com](https://aithietke.com/devops-la-gi-cung-hoc-devops-voi-minh-nhe-devops-101/)
* [CI CD Platforms](https://www.slideshare.net/slideshow/introduction-to-github-actions-145921786/145921786)
* [20 Top CI/CD Tools](https://www.mindbowser.com/ci-cd-pipeline-tools/)


* Figure 2: [medium.com](https://medium.com/better-programming/github-actions-in-action-3b10083cc700)
