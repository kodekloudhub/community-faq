# Playground mini-FAQ

KodeKloud playgrounds are available to PRO subscribers and allow you to try things out in sandboxed playgrounds at no additional cost.

* [Why can't I?](#why-cant-i)
* [Cloud IAM](#cloud-iam)
    * [AWS IAM](#aws-iam)
* [Kubernetes Clusters](#kubernetes-clusters)
* [How do I browse my service?](#how-do-i-browse-my-service)
* [How do I connect remotely to a Cloud Playground?](#how-do-i-connect-remotely-to-a-cloud-playground)

## Why can't I?

The majority of questions we handle on the forums are questions like "*Why can't I do X on this playground?*", normally in relation to the cloud playgrounds. These playgrounds have *limited* functionality and *restricted* access, i.e. it's not like you signed up for your own cloud account where you have full admin rights to do anything. There is of course nothing to stop you from signing up for your own cloud accounts - they are all free to sign up to, but you personally pay for any resources created which can get expensive quickly, especially if you forget to delete resources you created or you leave a door open and a hacker starts a bitcoin mining operation on your account! Our sandboxes, while limited, protect you from nasty surprises!

There are 3 main reasons

1. **Cost**. Many services are expensive to run. Also various configurations of services you are allowed to run like AWS EC2 where it's possible without constraints to launch a single instance that costs over 200 US dollars an hour! If we did not limit what can be done on a cost basis, the subscription price for PRO membership would have to be significantly increased!

    For some services (and this likely includes many AI ones), if there are not sufficient IAM controls on it to prevent large cost accumulation in the time the lab is active, then that service isn't getting enabled any time soon!

1. **Security**. We need to protect against privilege escalations, e.g. ability to create new users with more permissions than the user you log in as, and unacceptable use of resources. Hence the IAM is quite tightly locked down. Tighter control on IAM also enforces the cost control described above, preventing users from launching costly resources.
1. **Manageability**. Adding a service that isn't currently offered in the playground is not a simple case of "just switch it on". We maintain a pool of cloud provider accounts which are recycled at the end of every session. For each supported service, there is a lot of work involved in:
    * Planning what parts of that service can be enabled from a cost point of view.
    * Security reviews on what we should permit to be done with that service, and that we do not leave open a privilege escalation door.
    * Creating the automation required to clean up all resources related to that service when your session ends.

    We are gradually increasing the number of offered services on each playground, although we may add a service and later temporarily or permanently withdraw it if it is found that it is not cost effective or it manages to be hacked. If we do permanently withdraw a service that has associated tasks in KKE, then these tasks will be replaced with new ones.

For each of the cloud playgrounds, the start page lists the services available, the features of those services which you can use (note not all features of a particular service may be enabled), and constraints on each. Read the entire page, don't just press the Launch Now button at the top. Pay particular attention to what it says there, including any service limitations where you will see a `View Limits` link. Note that some of the published limits cannot be directly enforced at the point of use due to how the cloud providers work, and we can only detect violations later. Should you have exceeded any limit, you will generally receive a warning on your next session. Should you wish to dispute a warning, you can post in Discord.

What you can do should include anything that covered by labs in any of our cloud courses. Bottom line - if it's not listed, you can't launch it!

Note also that just because a service may be available, this does not mean that all its APIs are also available. This means that while you may be able to create a certain resource, not all the documented functionality of that resource may work without permission errors. These permission restrictions are usually in place due to one of the constraints in the list above.

* AWS - https://kodekloud.com/cloud-playgrounds/aws
* Azure - https://kodekloud.com/cloud-playgrounds/azure
* GCP - https://kodekloud.com/cloud-playgrounds/google

### Often asked about, but disabled

* **Azure DevOps** - Requires a high level of permissions, therefore would violate **security** policy, and also permit the creation of high **cost** resources, therefore not permitted in the general playground.
However, we launched a [specific playground](https://kodekloud.com/cloud-playgrounds/azure-devops) for this on May 2026 where Azure Devops is preinstalled with guardrails. You might not be able to do everything you want, but some features will be there.
* **Azure Entra ID** - Too permissive for playground use, although it may feature in controlled course labs in future.
* **Azure AI Foundry** - Likely insufficient controls to constrain model use which would result in high cost.
* **AWS Glue** - Possible to run up massive bills in a short time. Difficult to put guardrails on without making it unusable.
* **AWS Transit Gateway** - High per-minute operational cost.


## Cloud IAM

When you first log into a playground, you start with an initial user, usually something like `kk_labs_user_XX`. This has a set of permissions. In the playgrounds where you can create additional IAM resources, those resources must have specific names and cannot be granted any higher privilege than the user you log in as.

### Why can't I have admin access?

"I *need* admin access so I can practice x, y, z - please fix this for me!" - Er, no! That would allow you to circumvent everything detailed above.

Also, what if I were a criminal and got to know that KodeKloud playgrounds have unrestricted access? I would absolutely pay the PRO subscription from an untraceable account then spin up huge amounts of expensive infrastructure very quickly that could earn me much more in an hour than the subs fee cost!

### AWS IAM

* You can create `IAM::User` as long as the name starts with `iamuser_`. Users you create have a permissions boundary restricting their access to read-only. You can only *create* or *modify* resources via the `kk_labs` user you login as.
* You can create `IAM::Group` as long as the name starts with `iamgroup_`
* You can create `IAM:Role` with specific names. Must be one of
    * `lambda_execution_role`
    * `CodeDeployRole`
    * `EC2InstanceRole`
    * `CodePipelineServiceRole`
    * `eksClusterRole`
    * `eksWorkerNodeRole`

You cannot assign any IAM resource higher permissions than the user you first log in as. This would be a privilege escalation.

Also don't try to use terraform, CloudFormation, ARM templates etc that you find elsewhere on the Internet as they will almost certainly not work, again due to IAM restrictions.

# Kubernetes Clusters

Also a popular topic on the forums is "*I tried to launch an EKS/AKS/GKE cluster, but I got this permission error*". The permission errors are for the reasons stated in the previous paragraph. We have curated cluster builds that will work on the playgrounds. See [here](https://github.com/kodekloudhub/certified-kubernetes-administrator-course/tree/master/managed-clusters).

Note that `eksctl` is not supported on AWS playgrounds as it asserts IAM permissions that are not granted.

# How do I browse my service?

You have created a Kubernetes service in a Kube playground, or perhaps deployed nginx or apache in a Linux playground and you want to see this in your browser. How do you do this? For single node playgrounds this is straight forward. Simply note the port number your service is listening on and then use the `View Port` option:

![view-port](../img/view-port.png)

In the dialog box that comes up, enter your port number and your browser will open a new tab on the service.

For multi-node playgrounds such as [Kubernetes Multi Cluster](https://kodekloud.com/playgrounds/playground-kubernetes-multi-cluster) there is a bit more work to do. The `View Port` functionality can only connect to the node that the lab begins on, normally something like `student-node`. The clusters are running on other nodes which you have to SSH to, and as such `View Port` doesn't know about these. Therefore what we need to do is to set up a low-level port forward from the student node to another node where your server workload or Kubernetes node port service is running

Here is a worked example (using the Kubernetes Multi Cluster playground)

1. Create a service in `cluster1`

    ```bash
    kubectl run nginx --image nginx
    kubectl expose pod nginx --type NodePort --port 80 --target-port 80
    kubectl get svc nginx   # to get the node port number
    ```
1. Open another lab terminal tab and in this new tab, do the following
    ```bash
    apt update
    apt install -y socat
    ```
1. Still in the Terminal 2 tab, start the forwarding to your service. In this case, the node port for my nginx service was `30650`
    ```bash
    socat TCP-LISTEN:30650,fork TCP:cluster1-controlplane:30650
    ```
    Leave this running here for as long as you want to be able to browse the service.
1. Start `View Port` as described above and enter the node port number. You should now see the nginx welcome page in your browser.
1. Switch back to Terminal 1 to continue working.

If you have more than one service you want to access simultaneously.

1. Ensure each has a different node port.
1. Follow the above instructions for the first service
1. For additional services, open a new terminal window for each, then run only the `socat` command for that service's node port. You only need to install `socat` once.


# How do I connect remotely to a Cloud Playground?

You should install all the tools you are going to use first to your laptop, e.g. terraform, aws cli, azure cli etc.

## AWS

When you launch the playground, a credentials screen is presented wit the username and password for the console. Also provided are the `ACCESS KEY ID` and `SECRET ACCESS KEY`. Copy these and create environment variables as below:

**Linux/macOS**

```bash
export AWS_ACCESS_KEY_ID="replace-with-access-key-id"
export AWS_SECRET_ACCESS_KEY="replace-with-secret-access-key"
```

**Windows PowerShell**

```powershell
$env:AWS_ACCESS_KEY_ID="replace-with-access-key-id"
$env:AWS_SECRET_ACCESS_KEY="replace-with-secret-access-key"
```

Now all tools that talk to AWS e.g. aws cli, terraform AWS provider etc. will use these credentials.

Set up the terraform provider like this

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

## Azure

Note that you cannot create new resource groups in the playground. All resources must be deployed to the provided resource group.

When you launch the playground, a credentials screen is presented wit the username and password for the console. Also provided are all the values needed for remote access. Note that all the values below will be different on each invocation of the playground

1. Collect the `AZURE APP ID`, `AZURE TENANT ID` and `AZURE CLIENT SECRET` from the playground start page
1. Now copy `AZURE RESOURCE GROUP ID` which looks like this

    ```text
    /subscriptions/c2ad1f59-f801-4c0a-8fba-3825ea2fca1e/resourceGroups/kml_rg_main-db4ebfb17720
    ```

    This contains the remaining two values we need

    1. `SUBSCRIPTION ID` which is the `c2ad1f59-f801-4c0a-8fba-3825ea2fca1e` part
    1. `RESOURCE GROUP` which is the `kml_rg_main-db4ebfb17720`

1. Export these values as environment variables in your laptop's shell

    **Linux/macOS**

    ```bash
    export ARM_CLIENT_ID="replace-with-AZURE APP ID"
    export ARM_CLIENT_SECRET="replace-with-AZURE CLIENT SECRET"
    export ARM_TENANT_ID="replace-with-AZURE TENANT ID"
    export ARM_SUBSCRIPTION_ID="replace-with-SUBSCRIPTION ID"
    export RESOURCE_GROUP_NAME="replace-with-RESOURCE GROUP"
    export TF_VAR_resource_group_name="$RESOURCE_GROUP_NAME"
    ```

    **Windows PowerShell**

    ```powershell
    $env:ARM_CLIENT_ID = "replace-with-AZURE APP ID"
    $env:ARM_CLIENT_SECRET = "replace-with-AZURE CLIENT SECRETt"
    $env:ARM_TENANT_ID = "replace-with-AZURE TENANT ID"
    $env:ARM_SUBSCRIPTION_ID = "replace-with-SUBSCRIPTION ID"
    $env:RESOURCE_GROUP_NAME = "replace-with-RESOURCE GROUP"
    $env:TF_VAR_resource_group_name = $env:RESOURCE_GROUP_NAME
    ```

The terraform Azure provider will pick up the `ARM_` variables automatically.

Set up the terraform provider like this

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 5.1"
    }
  }
}

provider "azurerm" {
  resource_provider_registrations = "none"
  features {}
}

# We make this a var since each time you start a playground, it will be different.
# It will automatically be filled from the TF_VAR_resource_group_name environment variable.
variable "resource_group_name" {
  description = "Name of the existing Azure resource group"
  type        = string
}

# Use this resource to provide resource group to all resources that require one (i.e. most of them).
# By declaring this data source instead of providing the RG name as a string to other resources, it
# makes your plan fail fast if the RG name is wrong - which is a good thing!
data "azurerm_resource_group" "this" {
  name = var.resource_group_name
}

```

### Non-interactive login

If you need to perform a non-interactive login in scripts or terraform `local-exec`, so that it does not try to pop up a browser, this can be done using the environment variables you have set:

**Linux/macOS**

```bash
az login \
    --service-principal \
    --username "$ARM_CLIENT_ID" \
    --password "$ARM_CLIENT_SECRET" \
    --tenant "$ARM_TENANT_ID" \
    --subscription "$ARM_SUBSCRIPTION_ID"
```

**Windows PowerShell**

```powershell
az login `
    --service-principal `
    --username $env:ARM_CLIENT_ID `
    --password $env:ARM_CLIENT_SECRET `
    --tenant $env:ARM_TENANT_ID `
    --subscription $env:ARM_SUBSCRIPTION_ID
```

