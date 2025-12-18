
```yaml
---
- name: Manage Mailhog via Shell as podman user
  hosts: localhost
  become: true
  become_user: podman
  become_method: sudo
  become_flags: "-i"

  tasks:

    - name: Enable systemd lingering for podman user
      ansible.builtin.shell: loginctl enable-linger podman
      become_user: podman
      args:
        creates: /var/lib/systemd/linger/podman
      tags:
        - stop
        - start

    - name: Verify lingering status
      ansible.builtin.shell: loginctl show-user podman --property=Linger
      become_user: podman
      register: linger_result
      changed_when: false
      tags:
        - stop
        - start

    - name: Display linger status
      ansible.builtin.debug:
        msg: "{{ linger_result.stdout }}"
      tags:
        - stop
        - start

    - name: Stop Mailhog container
      ansible.builtin.shell: "podman stop mailhog"
      ignore_errors: true
      tags:
        - stop

    - name: Start Mailhog container
      ansible.builtin.shell: "podman start mailhog"
      tags:
        - start
```


```shell
ansible-playbook /vagrant/test_podman.yaml --tag "stop"
ansible-playbook /vagrant/test_podman.yaml --tag "start"
```