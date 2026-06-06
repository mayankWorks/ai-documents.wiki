### How to Check Your Shell

`echo $SHELL`


### Quick way to check which shell you're currently in:

`ps -p $$`


### To add the environment variable to the .zshrc file:


`echo 'export DOCKER_HOST="unix:///var/folders/mz/zrwrglkx0yl31f6d_qvt4q_40000gn/T/podman/podman-machine-default-api.sock"' >> ~/.zshrc`
`source ~/.zshrc`
