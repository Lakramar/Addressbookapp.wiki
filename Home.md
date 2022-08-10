UPSTREAM DOWNSTREAM DEMO

Using this address book application code created upstream and downstream Jenkins project.

Created separate jobs for each stage using freestyle project

  1. Compilation (compile)
  2. Code Review (program mistake detector pmd:pmd )
  3. Junit Testing (test)
  4. Code Coverage Analysis(using cobertura) (cobertura:cobertura)
  5. Packaging (package)
  
* From compile job select build other projects under post deploy actions then select "Code Review" job , the code review job will trigger once the compile job is completed and this is called downstream flow.

* From code Review job, select build after other jobs are built and select "Compile job" and in the post build actions select "Test job", the code review job will trigger once the compile job is completed and Test Job will trigger once the Code Review Job is completed.

* Likewise need to define for all jobs. Once we configure all the jobs then we just need to trigger compile job, automatically all other jobs will trigger in sequence without manual intervention.

We can view all the job status as below using build pipeline plugin

![image](https://user-images.githubusercontent.com/110925681/183807196-11d476f2-721f-417a-a03c-1ae6c5ebec35.png)

