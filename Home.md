# Extra Ansible Playbooks for OCP4

This repository consists of additional ansible playbooks for the following:

1. Run e2e tests against an existing OCP4 cluster

## Assumptions:

 - A bastion node is already created where these playbooks would run.
 - The required services are configured on the bastion node eg: HTTP, HAProxy, DNS, DHCP, etc. This can also be achieved by using [ocp4-helpernode](https://github.com/RedHatOfficial/ocp4-helpernode) playbook.
 - The cluster nodes are already created.
 - A healthy OpenShift 4 cluster in running state.
 - These playbooks are supported to use with https://github.com/ppc64le/ocp4_upi_powervm only.

## Set up variables

Make use of the sample file at `examples/vars.yaml`. Modify the values as per your cluster.

```
cp examples/vars.yaml .
```

## Use vars.yaml

This section sets the variables for the e2e playbook.

```
#ocp-e2e vars
test_dir: < Test directory path >
e2e_tests_git: < Git repo url for the e2e tests >
e2e_tests_git_branch: < Git repo branch for e2e tests >
e2e_tests_exclude_list_url: "< URL to list of testcases to be excluded >"
```

Below variables will be used by the overall environment of the playbooks.

```
workdir: < Directory to use for creating OCP configs >
e2e_tests_enabled: < Set to true to enable e2e tests playbook >
```

## Setting up inventory

Make use of sample file at `examples/inventory`.

```
cp examples/inventory .
```


## Run the playbook

Once you have configured the vars & inventory file, run the playbook using:

```
ansible-playbook  -i inventory -e @vars.yaml playbooks/main.yaml
```


License
-------

See LICENCE.txt
