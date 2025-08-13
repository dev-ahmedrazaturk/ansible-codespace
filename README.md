# ansible-codespace





python -m ensurepip --upgrade

pip install ansible

ansible --version



inventor.ini


[local]
localhost ansible_connection=local

---
- name: Hello world playbook
  hosts: localhost
  tasks:
    - name: Print hello message
      debug:
        msg: "Hello, DevOps students!"


ansible-playbook playbooks/hello.yml