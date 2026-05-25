Rather than copying the raw data from disk, a logical backup writes an SQL script that creates the database tables and populates them with data. A good practice in backing up SQL databases is to use incremental backup which only captures changes since the last backup.



<img width="700" height="" alt="Screenshot 2026-05-25 205417" src="https://github.com/user-attachments/assets/a8271a0a-2939-4798-896b-0329837d720f" /> \

The dump needs a mysql user to save the changes from. In this example, I've created a dedicated backupuser user for this 
backup. I've given this user some limited permissions.

<img width="400" height="" alt="Screenshot 2026-05-25 205454" src="https://github.com/user-attachments/assets/ed887033-7ac5-4a82-b646-321d21f84def" /> \

<img width="393" height="83" alt="Screenshot 2026-05-25 205528" src="https://github.com/user-attachments/assets/fae21bf4-c8bf-4873-b91a-fbe66a44de73" /> \


<img width="393" height="83" alt="Screenshot 2026-05-25 205528" src="https://github.com/user-attachments/assets/c11e9a19-a50e-4bec-8dd5-2f571a094506" /> \

<img width="1053" height="57" alt="Screenshot 2026-05-25 205554" src="https://github.com/user-attachments/assets/59558114-fc01-4f80-8c68-c56539873da7" /> \

<img width="1087" height="174" alt="Screenshot 2026-05-25 215455" src="https://github.com/user-attachments/assets/da97ae2d-1967-4e6a-b7f5-78d344290bf2" /> \
From 11.1 for backing up dump file.


Troubleshooting

<img width="683" height="43" alt="Screenshot 2026-05-25 215539" src="https://github.com/user-attachments/assets/fa64a10c-2fd4-4d6d-bb07-6c860a1e4d84" />
/home/student-a needs permission change for rsync to read it so use `sudo chmod 755 /home/student-a`

> By Erika
> Will edit later

