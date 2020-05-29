# Extra Ansible Playbooks for OCP4

This repository consists of additional ansible playbooks for the following:

1. Run e2e tests against an existing OCP4 cluster
2. Deploy Common Services

To-do list:

3. Run scale tests against an existing OCP4 cluster
4. Deploy Cloud Paks


## Assumptions:

 - A healthy OpenShift 4 cluster in running state.

## Setting up inventory

Make use of sample file at `examples/inventory`.

```
cp examples/inventory .
```

**IMPORTANT**: Run the playbooks by setting either all.yaml or specific playbook/variables environment file.

## 1. Run all playbooks

#### Setting up variables

Make use of the sample file at `examples/all.yaml`. Modify the values as per your cluster.

```
cp examples/all.yaml .
```

#### Run the playbook

Once you have configured the vars & inventory file, run the playbook using:

```
ansible-playbook  -i inventory -e @all.yaml playbooks/main.yaml
```

## 2. Run specific playbook

#### Setting up variables for e2e playbook

Make use of the sample file at `examples/e2e_vars.yaml`. Modify the values as per your cluster.

```
cp examples/e2e_vars.yaml .
```

#### Use e2e_vars.yaml

This section sets the variables for the e2e playbook.

```
#ocp-e2e vars
e2e_tests_enabled: < Set to true to enable e2e tests playbook >
e2e_tests_dir: < Test directory path >
e2e_tests_git: < Git repo url for the e2e tests >
e2e_tests_git_branch: < Git repo branch for e2e tests >
e2e_tests_exclude_list_url: "< URL to list of testcases to be excluded >"
e2e_upgrade_image: "< Cluster will be upgraded to this image by e2e >"
golang_tarball: "< HTTP URL for golang tarball >"
```

***

#### Setting up variables for Common Services playbook

Make use of the sample file at `examples/cs_vars.yaml`. Modify the values as per your cluster.

```
cp examples/cs_vars.yaml .
```

***

### Run the specific playbook

Once you have configured the vars & inventory file, run the specific playbook using:

```
ansible-playbook  -i inventory -e @<playbook_vars.yaml> playbooks/main.yaml
```

License
-------

See LICENCE.txt
