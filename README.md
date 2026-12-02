# LDAP
### Описание/Пошаговая инструкция выполнения домашнего задания:
1) Установить FreeIPA<br>
2) Написать Ansible-playbook для конфигурации клиента<br><br>
____________________________________________________________________

Поднимаем стенд из [Vagrantfile](https://github.com/mrigorevich/otus_ldap/blob/main/Vagrantfile) (в нашем случае ansible на отдельной ВМ, в файле закомментирован).<br>
`vagrant up`<br><br>
На хостовой машине скопируем в shared ключи, созданные vagrant и перейдем в ВМ ansible.<br>
`cp *key ~/.ssh/`<br>
`chmod 600 ~/.ssh/*key`<br><br>
<img width="974" height="100" alt="image" src="https://github.com/user-attachments/assets/3bf47ee0-48b1-423b-ac6f-0b9bd863fb3f" /><br><br>
Запустим [playbook.yml](https://github.com/mrigorevich/otus_ldap/blob/main/playbook.yml) для конфигурации сервера:<br>
`ansible-playbook -i hosts.ini playbook.yml –tags “ipa”` (ВМ ipa у нас перезагрузится)<br><br>
На ВМ ipa:<br>
`vi /etc/hosts` # добавим адрес 192.168.57.10 для ipa.otus.lan<br>
`ipa-server-install` # конфигурируем IPA<br><br>
<img width="746" height="665" alt="image" src="https://github.com/user-attachments/assets/35818cff-d010-4c6c-854b-368b7862b010" /><br><br>
На хостовой машине заходим в браузере на ipa.otus.lan (предварительно прописав в hosts):<br><br>
<img width="974" height="406" alt="image" src="https://github.com/user-attachments/assets/08592bc0-bd1f-4316-a654-24bc7fb82587" /><br><br>
Создадим пользователя “student” в веб-интерфейсе:<br><br>
<img width="974" height="37" alt="image" src="https://github.com/user-attachments/assets/e627b4d1-e61d-46a8-9c54-a48e121ae897" /><br><br>
На ВМ ansible запустим playbook.yml для конфигурации клиентов:<br>
`ansible-playbook -i hosts.ini playbook.yml –tags “client”`<br><br>
Пробуем залогиниться на клиентских ВМ (при логине меняем пароль с критериями сложности):<br><br>
<img width="974" height="122" alt="image" src="https://github.com/user-attachments/assets/aba89a43-c916-4aa0-95fd-2658a09e4e5b" /><br><br>
<img width="364" height="200" alt="image" src="https://github.com/user-attachments/assets/531b2a43-47d5-446f-9203-ebf954479f64" /><br><br>
Доступ есть на обеих клиентских машинах, задача готова.
