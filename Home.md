Welcome to the server-build wiki!

## 1_createuser.yml
```yaml
---
- name: create user account
  hosts: localhost
  roles:
    - hemanth22.createuser
```

```shell
ansible-playbook 1_createuser.yml -e "usern=bitroidsupp"
ansible-playbook 1_createuser.yml -e "usern=bitroidprod"
ansible-playbook 1_createuser.yml -e "usern=bitroidrel"
```

## 2_createssh.yml

```yaml
---
- name: Ensure SSH directory and files exist
  hosts: localhost
  remote_user: "{{ usern }}"
  tasks:
    - name: Create SSH directory
      ansible.builtin.file:
        path: "/home/{{ usern }}/.ssh"
        owner: "{{ usern }}"
        group: "{{ usern }}"
        state: directory
        mode: '0700'

    - name: Create empty known_hosts file
      ansible.builtin.file:
        path: "/home/{{ usern }}/.ssh/known_hosts"
        owner: "{{ usern }}"
        group: "{{ usern }}"
        state: touch
        mode: '0644'

    - name: Create empty authorized_keys file
      ansible.builtin.file:
        path: "/home/{{ usern }}/.ssh/authorized_keys"
        owner: "{{ usern }}"
        group: "{{ usern }}"
        state: touch
        mode: '0644'

    - name: Create empty .bashrc file
      ansible.builtin.file:
        path: "/home/{{ usern }}/.bashrc"
        owner: "{{ usern }}"
        group: "{{ usern }}"
        state: touch
        mode: '0644'
```

```shell
ansible-playbook 2_createssh.yml -e "usern=bitroidsupp"
ansible-playbook 2_createssh.yml -e "usern=bitroidprod"
ansible-playbook 2_createssh.yml -e "usern=bitroidrel"
```

## 3_generatessh.yml

```yaml
---
- name: Generate SSH key declaratively using the user module
  hosts: localhost
  remote_user: "{{ usern }}"
  tasks:
    - name: Ensure the user's SSH key is present and configured correctly
      ansible.builtin.user:
        name: "{{ ansible_user | default(omit) }}" # Uses the current SSH user
        generate_ssh_key: true
        ssh_key_type: rsa
        ssh_key_bits: 2048
        ssh_key_file: .ssh/id_rsa
        ssh_key_passphrase: "" # Empty string for no passphrase
        state: present
      become: false # This task runs as the remote user, not root
```

```shell
ansible-playbook 3_generatessh.yml -e "usern=bitroidsupp"
ansible-playbook 3_generatessh.yml -e "usern=bitroidprod"
ansible-playbook 3_generatessh.yml -e "usern=bitroidrel"
```

## 4_vault_public.txt

```
cat /home/bitroidpss/.ssh/id_rsa.pub
ansible-vault create /var/tmp/pss_ssh_key.yml
public_key: "ssh-rsa TestTestTestTes... bitroidpss@host"
```

## 5_installkeys.yml

```yaml
- name: install bitroidpss keys to user
  hosts: localhost
  remote_user: "{{ usern }}"
  vars_files:
    - /var/tmp/pss_ssh_key.yml

  tasks:
    - name: Install public key of bitroidpss into authorized_keys
      authorized_key:
        user: "{{ usern }}"
        state: present
        key: "{{ public_key }}"
```

```shell
ansible-playbook 5_installkeys.yml -e "usern=bitroidsupp" --ask-vault-pass
ansible-playbook 5_installkeys.yml -e "usern=bitroidrel" --ask-vault-pass
ansible-playbook 5_installkeys.yml -e "usern=bitroidprod" --ask-vault-pass
```

## 6_copyjob.yml

```yml
---
- name: copy files from .ssh to /var/tmp
  hosts: localhost
  become: true
  become_user: "{{ usern }}"
  gather_facts: false
  tasks:
    - name: create a directory
      ansible.builtin.file:
        path: "/var/tmp/{{ usern }}/"
        state: directory
        owner: "{{ usern }}"
        group: "{{ usern }}"
        mode: "0777"

    - name: copy public key
      ansible.builtin.copy:
        src: "/home/{{ usern }}/.ssh/id_rsa.pub"
        dest: "/var/tmp/{{ usern }}/id_rsa.pub"
        remote_src: true
        owner: "{{ usern }}"
        group: "{{ usern }}"
        mode: '0644'
```

```shell
ansible-playbook  6_copyjob.yml -e "usern=bitroidsupp"
ansible-playbook  6_copyjob.yml -e "usern=bitroidrel"
ansible-playbook  6_copyjob.yml -e "usern=bitroidprod"
```

## 7_add_authorized_keys.yml

```yml
---
- name: copy files from .ssh to /var/tmp
  hosts: localhost
  gather_facts: false
  tasks:
    - name: fetching keys from "{{ usern }}"
      ansible.builtin.slurp:
        src: "/var/tmp/{{ usern }}/id_rsa.pub"
      register: keydata

    - name: append key from fetched data
      ansible.builtin.blockinfile:
        path: "/home/{{ target_user }}/.ssh/authorized_keys"
        block: |
          ##server "{{ usern }}"
          {{ keydata.content | b64decode }}
        marker: ""
```

```shell
ansible-playbook 7_add_authorized_keys.yml -e "usern=bitroidsupp target_user=bitroidpss"
ansible-playbook 7_add_authorized_keys.yml -e "usern=bitroidprod target_user=bitroidpss"
ansible-playbook 7_add_authorized_keys.yml -e "usern=bitroidrel target_user=bitroidpss"
```

or 

## 7_add_keys.yml

```yaml
---
- name: copy files from .ssh to /var/tmp
  hosts: all
  remote_user: "{{ usern }}"
  gather_facts: false
  tasks:
    - name: copy public key
      ansible.builtin.copy:
        src: "/var/tmp/{{ usern }}/id_rsa.pub"
        dest: "/home/{{ usern }}/.ssh/id_rsa.pub"

    - name: copy private key
      ansible.builtin.copy:
        src: "/var/tmp/{{ usern }}/id_rsa"
        dest: "/home/{{ usern }}/.ssh/id_rsa"
```


```shell
setfacl -m u:bitroidpss:rwx /var/tmp/bitroidsupp/id_rsa.pub
setfacl -m u:bitroidpss:rwx /var/tmp/bitroidsupp/id_rsa
setfacl -m u:bitroidpss:rwx /var/tmp/bitroidprod/id_rsa.pub
setfacl -m u:bitroidpss:rwx /var/tmp/bitroidprod/id_rsa
setfacl -m u:bitroidpss:rwx /var/tmp/bitroidrel/id_rsa.pub
setfacl -m u:bitroidpss:rwx /var/tmp/bitroidrel/id_rsa
```

```shell
ansible-playbook 7_add_keys.yml -i uklpapeci400c, -e "usern=bitroidsupp"
ansible-playbook 7_add_keys.yml -i uklpapeci400c, -e "usern=bitroidprod"
ansible-playbook 7_add_keys.yml -i uklpapeci400c, -e "usern=bitroidrel"
```