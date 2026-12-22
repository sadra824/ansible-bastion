# Kubeconfig drop-in directory

Place your kubeconfig files here (for example `production.yaml`) and reference
them from `bastion_kubeconfigs` in `inventory/production/group_vars/bastion.yml`.

Everything in this directory except this README is ignored by Git. Keep the
files readable only by you: `chmod 600 files/kubeconfigs/*.yaml`.
