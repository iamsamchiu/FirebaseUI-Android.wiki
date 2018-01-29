# Jenkins Pipeline as code

## Domain Specific Language
A pipeline is a `Groovy script` that tells jenkins what to do when your Pipeline is run.

### node
The `node` method allocates an executor and creates a temporary workspace.  
```jenkinsfile
node('[SPECIFIED_LABEL]') {
    …
}
// [SPECIFIED_LABEL]: specified a name or label for the node
```  
若沒有指定label或name，jenkins就任意指派可用的node來執行。


## Example
```groovy
def gradle(command) {  // groovy function: 封裝 ./gradlew 指令
	sh "./gradlew ${command}"
}

node('master') { // 指定到master node執行此 job
	stage('Sync Source Code') { //自定義stage名稱，執行後會在job detail頁面顯示
		// checkout source code
		// repository uri 已在job configuration裡設定了，所以不用指定
		checkout scm
	}

	stage('Gradle Build') {
		gradle 'clean assembleDebug check jacocoTestReport'
	}

	stage('Publishing Reports') {
		// parse reports並發佈在job detail頁面
		// androidLint, checkstyle, findbugs, pmd, dry, jacoco皆是jenkins plugins
		// 若不知道如何寫groovy script，job頁面功能選單有pipeline syntax可協助
		androidLint 	canComputeNew: false, 
				defaultEncoding: '', 
				healthy: '', 
				pattern: '**/lint*.xml', 
				unHealthy: ''
		checkstyle 	canComputeNew: false, 
				defaultEncoding: '', 
				healthy: '', 
				pattern: '**/build/reports/checkstyle/checkstyle*.xml', 
				unHealthy: ''
		findbugs 	canComputeNew: false, 
				defaultEncoding: '', 
				excludePattern: '', 
				healthy: '', 
				includePattern: '', 
				pattern: '**/build/reports/findbugs*.xml', 
				unHealthy: ''
		pmd 	canComputeNew: false, 
			defaultEncoding: '', 
			healthy: '', 
			pattern: '**/build/reports/pmd*.xml', 
			unHealthy: ''
		dry 	canComputeNew: false, 
			defaultEncoding: '', 
			healthy: '', 
			pattern: '**/build/reports/cpd*.xml', 
			unHealthy: ''
		jacoco()
	}

	stage('Archive build output') {
		// archive apk
		archive '**/*.apk'
	}
}

```




### References  
[Pipeline as Code with Jenkins][pipeline_as_code_with_jenkins]    
[Pipeline Official][pipeline_official]   
[Pipeline Example][pipeline_example]  
[Publishing HTML reports in Pipeline][publishing_html_reports]  
[Jenkins Pipeline Tutorial][jenkins_pipeline_tutorial]  
[Building a continuous delivery pipeline with gradle and jenkins][pipeline_gradle_jenkins]  
[specified for property 'reports.enabled File Report Destinations' as it is a directory][findbug_issue]  
[pipeline plugin tutorial(deprecated)][pipeline_plugin_tutorial]  


[pipeline_as_code_with_jenkins]: https://jenkins.io/solutions/pipeline/ "Pipeline as Code with Jenkins"  
[pipeline_official]: https://jenkins.io/doc/book/pipeline/ "Pipeline"
[pipeline_example]: https://jenkins.io/doc/pipeline/examples/ "Pipeline Example"
[publishing_html_reports]: https://jenkins.io/blog/2016/07/01/html-publisher-plugin/ "Publishing HTML reports in Pipeline"
[jenkins_pipeline_tutorial]: https://www.sourcefield.nl/post/jenkins-pipeline-tutorial/ "Jenkins Pipeline Tutorial"  
[pipeline_gradle_jenkins]: https://www.slideshare.net/SpringCentral/cd-pipeline-gradlejenkins "Building a continuous delivery pipeline with gradle and jenkins"
[findbug_issue]: https://stackoverflow.com/questions/39398755/how-can-i-generate-both-xml-and-html-reports-from-the-findbugs-plugin-in-gradle "specified for property 'reports.enabled File Report Destinations' as it is a directory"
[pipeline_plugin_tutorial]: https://github.com/jenkinsci/pipeline-plugin/blob/master/TUTORIAL.md#manual-loading "pipeline plugin tutorial (deprecated)"











