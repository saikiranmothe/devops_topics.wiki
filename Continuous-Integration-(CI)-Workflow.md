# Continuous Integration - Build - test - deploy 

 * Primary moto/need of CI is to deploy working/bug free code

 * Build the code
   * Install code dependencies
 * code analysis ( check indentation/lint errors - **Linting**) 
 * Run test cases, Generate test reports 
 * Deploy code

# Deployment to VM(EC2 instances) 
  * 
{{#mermaid:sequenceDiagram
      participant Alice
      participant Bob
      Alice->>John: Hello John, how are you?
     loop Healthcheck
      John->John: Fight against hypochondria
    end
   Note right of John: Rational thoughts <br/>prevail...
   John-->>Alice: Great!
   John->>Bob: How about you?
   Bob-->>John: Jolly good!
}} 

![Continuous integration tools ](https://jrebel.com/wp-content/uploads/2013/08/investigate-these-tools.jpg)

![Continuous Integration workflow](https://i.pinimg.com/originals/8b/7d/c3/8b7dc342066bf52592c6465ce86a36f3.png)

![Kubernetes CI CD workflow](https://cdn.thenewstack.io/media/2018/07/d00605db-c1cdpiplin.png)


* Maintain a code repository.
* Automate the build.
* Make the build self-testing.
* Everyone commits to the baseline every day.
* Every commit (to baseline) should be built.
* Keep the build fast.
* Test in a clone of the production environment.
* Make it easy to get the latest deliverables. 





