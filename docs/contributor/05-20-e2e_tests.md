# End-to-End Tests of BTP Manager Installation

## Overview

The following end-to-end (E2E) tests check if you can install, upgrade and uninstall BTP Manager:

- `e2e-tests` for checking installation and uninstallation of a given BTP Manager version
- `e2e-upgrade-tests` for checking BTP Manager upgradability from one version to another

The flows of the tests are similar. The upgrade tests contain extra steps for checking whether BTP Manager works as expected after upgrading to a new version. You can see the differences between the tests in the descriptions of the tests' flows below.

#### E2E Tests for Installation and Uninstallation Flow

1. Create a Kubernetes cluster.
2. Wait for the BTP Manager image to be available in the registry.
3. Install BTP Manager using `make deploy`.
4. Verify if deployment is in the `Available` state.
5. Install BtpOperator. 
6. Verify if BtpOperator has the `Ready` status equal to `True`. 
7. Create a ServiceInstance and ServiceBinding with either real or dummy credentials. 
8. Verify if the ServiceInstance and ServiceBinding have the `Ready` status set to the following values:
     - `True` if you use real credentials.
     - `NotProvisioned` if you use dummy credentials.
9. Verify if BTP Manager properly handles multiple BtpOperator custom resources (CRs).
10. Change the SAP BTP service operator deployment's image to a non-existing one.
11. Verify if BTP Manager reconciles the deployment and restores the correct image.
12. Create a ConfigMap with configuration for BTP Manager.
13. Verify if BTP Manager reads the configuration from the ConfigMap.
14. Delete the ConfigMap.
15. Create a Secret with parameters for the ServiceInstance.
16. Verify if the SAP BTP service operator reconciles the ServiceInstance.
17. Try to uninstall BtpOperator without the `force delete` label. 
18. Verify if the deprovisioning safety measures work. 
19. Add the `force delete` label to BtpOperator CR. 
20. Verify if BtpOperator, ServiceInstance CustomResourceDefinition (CRD) and ServiceBinding CRD were deleted. 
21. Uninstall BTP Manager. 

#### E2E Tests for Upgradability Flow

1. Create a Kubernetes cluster. 
2. Wait for the new BTP Manager image to be available in the registry.
3. Download the manifest for the latest release.
4. Install the latest release of BTP Manager using `kubectl apply`.
5. Verify if deployment is in the `Available` state.
6. Install BtpOperator.
7. Verify if BtpOperator has the `Ready` status equal to `True`.
8. Create a ServiceInstance and ServiceBinding with real credentials.
9. Verify if the ServiceInstance and ServiceBinding have the `Ready` status set to `True`.
10. Upgrade BTP Manager to the new version using `make deploy`.
11. Verify if deployment is in the `Available` state.
12. Verify if the existing ServiceInstance and ServiceBinding have the `Ready` status set to `True`.
13. Create a new ServiceBinding with real credentials.
14. Verify if the new ServiceBinding has the `Ready` status set to `True`.
15. Try to uninstall BtpOperator without the `force delete` label.
16. Verify if the deprovisioning safety measures work.
17. Add the `force delete` label to BtpOperator CR.
18. Verify if BtpOperator, ServiceInstance CRD and ServiceBinding CRD were deleted.
19. Uninstall BTP Manager.

### CI Pipelines
 
The GitHub Actions workflows execute the following tests:

- [`run-e2e-tests-reusable.yaml`](../../scripts/testing/run_e2e_module_tests.sh) 
- [`run-e2e-upgrade-tests-reusable.yaml`](../../scripts/testing/run_e2e_module_upgrade_tests.sh)

The Kubernetes cluster is created, and the sources are checked out.
The workflows wait till the binary image is available for fetching.
The scripts create the required prerequisites, get the BTP Manager and BtpOperator installed or upgraded, validate expected statuses, and get BtpOperator and BTP Manager uninstalled.

### Real Credentials

When a release workflow runs with `credentials == 'real'`, the following happens automatically:

1. The `create-sm-service-binding` job runs before the tests. It performs the following steps:
   1. Downloads and installs the btp CLI.
   2. Requests a GitHub-issued OIDC JWT token.
   3. Logs in to SAP BTP using that JWT.
   4. Creates a Service Manager service binding with a dynamically generated name on the `e2e-test-sm` Service Manager instance in the `e2e-test-btp-manager` subaccount of the `kyma-gopher` global account in the Canary environment.
   5. Outputs the binding name (`sm-binding-name`) and the SM instance ID (`sm-instance-id`) for downstream jobs.

2. Each test job (`run-e2e-tests-reusable`, `run-e2e-upgrade-tests-reusable`, `run-performance-tests-reusable`) receives `sm-binding-name` as an input and performs the following steps:
   1. Downloads the btp CLI and obtains its own OIDC JWT.
   2. Logs in to SAP BTP.
   3. Fetches the credentials from the named binding.
   4. Base64-encodes the values and injects them into the `sap-btp-manager` Secret resource.

3. After all tests finish, a `delete-sm-credentials` job runs unconditionally. It performs the following steps:
   1. Logs in to SAP BTP using a fresh OIDC JWT.
   2. Lists and deletes all service bindings on the Service Manager instance, regardless of whether the tests passed or failed.

The release workflows declare `id-token: write` permission to allow GitHub to issue OIDC tokens.
