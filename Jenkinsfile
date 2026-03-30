@Library('jenkins-shared-library')_ 

def configMap = [
    project : "roboshop",
    component : "shipping"
]

if( !env.BRANCH_NAME.equalsIgnoreCase('main')){
    javaEKSPipeline.call(configMap)
}
else {
    echo "Proceed with PROD process"
}
