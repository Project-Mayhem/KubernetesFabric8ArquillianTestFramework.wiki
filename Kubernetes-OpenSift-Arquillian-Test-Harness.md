This is a test framework that will validate the operational readiness of a Kubernetes cluster with Docker containers.

[Development Environment Setup](https://github.com/Project-Mayhem/KubernetesFabric8ArquillianTestFramework/wiki/Cluster-Testing-Setup-Informatoin)

## Test Session Life-Cycle
The kubernetes configuration is applied once per test suite. This means that the environment is getting created once per test suite and then multiple test cases are run against that environment. To encapsulate everything that has been applied to kubernetes as part of the current test suite, the notion of "session" is used.

In order to distinguish which pods, services and replication controllers have been created as part of the testing session, anything that is created using the arquillian extension, will be created inside a unique namespace per session. This namespace is also going to be used to cleanup everything after the end of the suite or upon termination of the process.

The Session is also made available to the test cases as an arquillian resource (see below).(Ref. Resource: [Fabric8 Test Guide](https://fabric8.io/guide/testing.html))

## Analyzing Failed Test
If a test fails you may want to look inside the Kubernetes namespace took at the failed pods. By default the namespace gets garbage collected immediately.<br>

To delay this you can use these environment variables:<br>

FABRIC8_NAMESPACE_CONFIRM_DESTROY set this to 'true' to force the user to type 'Q' in the command line terminal to terminate the namespace<br>
FABRIC8_NAMESPACE_DESTROY_TIMEOUT set this to the number of seconds to keep the namespace around for before destroying it.(Ref. Resource: [Fabric8 Test Guide](https://fabric8.io/guide/testing.html))<br>

## Running Multiple Test at the Same Time
Different integration tests can be running at the same time on the same kubernetes environment.<br>

If so, you may get exceptions and output of the form:<br>

_Waiting for: SomeException....<br>_
_Waiting for: SomeException....<br>_

## Assertion Libraries 
Different assertion libraries are used, based on the test case:<br>
* [kubernetes-assertions](https://github.com/fabric8io/fabric8/tree/master/components/kubernetes-assertions) provides a set of [assertj assertions](http://ww1.assertj.org/) of the form assertThat(kubernetesResource) for working with the kubernetes-api
* [jolokia-assertions](https://github.com/fabric8io/fabric8/tree/master/components/jolokia-assertions) makes it easy to perform assertions on remote JVMs via JMX using Jolokia over HTTP/JSON
* [kubernetes-jolokia](https://github.com/fabric8io/fabric8/tree/master/components/kubernetes-jolokia) makes it easy to work with the Jolokia Client API and Java containers running in Pods inside Kubernetes which expose the Jolokia port