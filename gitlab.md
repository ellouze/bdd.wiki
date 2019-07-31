image: release.mobypic.dev.echonet/docker/maven:3.5-jdk-8-alpine

before_script:
  ##
  ## Optionally, if you will be using any Git commands, set the user name and
  ## and email.
  ##
  - git config --global user.email $GITLAB_USER_EMAIL
  - git config --global user.name $GITLAB_USER_NAME

variables:

  # This will supress any download for dependencies and plugins or upload messages which would clutter the console log.
  # `showDateTime` will show the passed time in milliseconds. You need to specify `--batch-mode` to make this work.
  MAVEN_OPTS: "-Dmaven.repo.local=.m2/repository -Dorg.slf4j.simpleLogger.log.org.apache.maven.cli.transfer.Slf4jMavenTransferListener=WARN -Dorg.slf4j.simpleLogger.showDateTime=true -Djava.awt.headless=true"
  # As of Maven 3.3.0 instead of this you may define these options in `.mvn/maven.config` so the same config is used
  # when running from the command line.
  # `installAtEnd` and `deployAtEnd`are only effective with recent version of the corresponding plugins.
  MAVEN_CLI_OPTS: "-s .m2/settings.xml --batch-mode --errors --fail-at-end --show-version -DinstallAtEnd=true -DdeployAtEnd=true"
  TEST_OPTS: "-DskipTests=false -DskipITs=false -Dci-triggering -Djacoco-unit-tests -Dintegration-tests -Djacoco-integration-tests -Dmaven.test.failure.ignore=true -Dtest=**/*Test.java -Dit.test=**/*LocalIT.java -Dsurefire.failIfNoSpecifiedTests=false -Dit.failIfNoSpecifiedTests=false -Dsurefire.timeout=64 -Dsurefire.parallel.forcedTimeout=5 -Dfailsafe.timeout=304"
  Code_AP: "19560"
  Penta: "WLDD0"
  MVN_FULL_OPTS: "-s .m2/settings.xml --batch-mode --errors --fail-at-end --show-version -DinstallAtEnd=true -DdeployAtEnd=true -DskipTests=false -DskipITs=false -Dci-triggering -Djacoco-unit-tests -Dintegration-tests -Djacoco-integration-tests -Dmaven.test.failure.ignore=true -Dtest=**/*Test.java -Dit.test=**/*LocalIT.java -Dsurefire.failIfNoSpecifiedTests=false -Dit.failIfNoSpecifiedTests=false -Dsurefire.timeout=64 -Dsurefire.parallel.forcedTimeout=5 -Dfailsafe.timeout=304 -DdeployFileRepositoryUrl=http://mobypic.fr.net.intra:31931/artifactory/wldd-maven-snapshot-local/"
  # Repository used to deploy ara modules on NEXUS $NEXUS_RELEASES_REPO_URL for releases, $NEXUS_SNAPSHOTS_REPO_URL for snapshots
  DEPLOY_FILE_REPOSITORY_URL: $NEXUS_RELEASES_REPO_URL
  # Version deployed on repository (release or snapshot)
  DEPLOY_VERSION: "2.0.5"

stages:
  - Build
  - Tests
  - Qualimetry
  - Package
  #- Deployment

# Cache downloaded dependencies and plugins between builds.
# To keep cache across branches add 'key: "$CI_JOB_REF_NAME"'
cache:
  paths:
    - .m2/repository
    - target/
    - wadoop-ara/target/
    - wadoop-domain/target/
    - wadoop-application/target/
    - wadoop-infrastructure/target/
    - wadoop-exposition/target/
    - gvapi-domain/target/
    - gvapi-application/target/
    - gvapi-infrastructure/target/
    - gvapi-exposition/target/
  # keep cache across branch
  key: "$CI_BUILD_REF_NAME"

maven:
  stage: Build
  script:
    - 'mvn $MAVEN_CLI_OPTS package'
  allow_failure: false
  when: manual

junit:
  stage: Tests
  dependencies:
    - maven
  script:
    - 'mvn $MAVEN_CLI_OPTS $TEST_OPTS verify'

sonar:
  stage: Qualimetry
  dependencies:
    - junit
  script:
    - mvn $MAVEN_CLI_OPTS clean install 
    - mvn $MAVEN_CLI_OPTS sonar:sonar -Dsonar.host.url=$SONAR_URL -Dsonar.login=$SONAR_TOKEN
    #- mvn $MAVEN_CLI_OPTS sonar:sonar -Dsonar.host.url=$SONAR_URL -Dsonar.login=$SONAR_TOKEN -Dsonar.jacoco.reportPaths='/builds/wadoop/wadoop-back/target/coverage-reports/jacoco-ut.exec,/builds/wadoop/wadoop-back/target/coverage-reports/jacoco-it.exec'
    - curl -k -u '$SONAR_TOKEN:' 'https://improve.mobypic.staging.echonet/dashboard?id=com.bnpparibas.sit.risk.wadoop%3Awadoop-parent&metric=coverage'
  coverage: '/[0-9]{0,3}.[0,9]%/'

maven-deploy:
  stage: Package
  script:
    # Update version in each pom.xml
    - mvn $MAVEN_CLI_OPTS -Dmaven.test.skip=true clean versions:set -DnewVersion=$DEPLOY_VERSION
    # Build artifacts with the new version
    - mvn $MAVEN_CLI_OPTS install
    # Deploy the new version, use -Pnexus to deploy artifacts on Nexus (artifactory by default)
    - mvn $MAVEN_CLI_OPTS -Pnexus -DskipTests=true -DskipITs=true -DdeployFileRepositoryUrl=$DEPLOY_FILE_REPOSITORY_URL deploy

  when: manual