pipeline {
	agent {label 'slave2'}
	stages {
		stage("code cloning") {
			steps {
				echo "cloning code to local terminal"
				git credentialsId: 'github', url: 'https://github.com/NikhilPai55/myappsample.git'
			}
		}
	}
}
