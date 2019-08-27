 **DevOps is the combination of cultural philosophies, practices, and tools that increases an organization’s ability to deliver applications and services at high velocity**

### Benefits of DevOps process/culture: 
* Speed
* Rapid Delivery 
* Scale 
* Improved Collaboration
* Security
* deploy software more frequently
* Happier teams 
* Better products
* Lower costs 
* Higher quality 
* Faster time to market 
* Low risk releases 
* Build quality code/product
* Work in small batches
* Computers perform repetitive tasks, people solve problems
* Relentlessly pursue continuous improvement
* Everyone is responsible

### DevOps Practices(Responsibilities)
* Maintain a code repository.
* Automate the build.
* Make the build self-testing.
* Everyone commits to the baseline(master branch) every day.
* Every commit (to baseline) should be built.
* Keep the build fast.
* Test in a clone of the production environment.
* Make it easy to get the latest deliverables.
* Maintaining Source code management using version control systems
* Continuous Integration - **Build - test - deploy** 
   * Primary moto/need of CI is to deploy working/bug free code
   * deploy software more frequently
   * Happier teams 
   * Better products
   * Lower costs 
   * Higher quality 
   * Faster time to market 
   * Low risk releases 
* **Continuous Delivery**
    * Continuous Delivery is the ability to get changes of all types—including new **features**, **configuration changes**, bug fixes and experiments—into production, or into the hands of users, safely and quickly in a sustainable way.

  ###  **Principles**
  **There are five principles at the heart of continuous delivery:**
   * Build quality in
   * Work in small batches
   * Computers perform repetitive tasks, people solve problems
   * Relentlessly pursue continuous improvement
   * Everyone is responsible

* Infrastructure as a code
* Site reliability ( make sure application working reliable/stable)
* Microservices
* Monitering and Logging
* Collaboration and communication 
* Supporting releases
* documenting necessary processes
* managing security practices 
* managing database administration tasks(DB backup, replica data sync)
* User/Identity Management (AWS IAM - using access to dev, managers, QAs (read, write, read-write access to resources) 
* Update DevOps processes as necessary. 
* Root-cause analysis of problem - Document root cause of problem/solution. 
* Follow Agile process(Scrum)
* Escalate infrastructure issues in standup meetings.
* Manage Firewall rules
* Audit servers/infrastructure resources according to PCI compliance.


### GIT - Distributed version control system 
  * git add  - Add files to version control
  * git commit - create a version with proper commit message
  * git push  - Push changes to remote repository 
  * git pull  
  * git branch 
    * git branch branchname - create branch
    * git branch -D branchname - Delete branch
  * git tag 
    * creates **release** tag 
  * git clone repository_url - download remote repository



### Maintaining Source code management (SCM) - GITHUB / GITLAB / BITBUCKET 
   * Create **repository** 
   * Manage users/ giving **access** to developers to repository 
   * Maintain **branching strategies **
      * only create branches with specific naming conventions  
   * Enforcing **Pull request** standard ( Minimum two approvers required before merging a branch to master) 

# Continuous Integration - Build - test - deploy 

 * Primary moto/need of CI is to deploy working/bug free code

 * Build the code
   * Install code dependencies
 * code analysis ( check indentation/lint errors - **Linting**) 
 * Run test cases, Generate test reports 
 * Deploy code



![Continuous integration tools ](https://jrebel.com/wp-content/uploads/2013/08/investigate-these-tools.jpg)

![Continuous Integration workflow](https://i.pinimg.com/originals/8b/7d/c3/8b7dc342066bf52592c6465ce86a36f3.png)

![Kubernetes CI CD workflow](https://cdn.thenewstack.io/media/2018/07/d00605db-c1cdpiplin.png)




