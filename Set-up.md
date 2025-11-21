> [!WARNING]
> [CEVIGS does **NOT** provide any warranty or liability for how you use this code!](https://github.com/CEVIGS/pfpA/blob/main/LICENSE); 
>
> Use at your own risk!
> 
> ###### if you find bugs in the software do feel free to use [the issue tracker](https://github.com/CEVIGS/pfpA/issues)

0. make a github account
1. Use [this repository](https://github.com/CEVIGS/pfpA) as a template. (NOT FORK)
![](https://github.com/user-attachments/assets/6eeb5ec0-2bf8-4894-91b2-78c80e485677)

---

<img width="726" height="308" alt="image" src="https://github.com/user-attachments/assets/67306489-d94b-463b-8a0c-0be7e4a0095a" />

---
It is recommended to set the visibility to private:

<img width="1257" height="839" alt="image" src="https://github.com/user-attachments/assets/9a13059e-846c-4b2e-a909-7b3d580c004f" />

---

<img width="891" height="443" alt="image" src="https://github.com/user-attachments/assets/30826bc4-c37f-47f1-8189-93b8a4202e1d" />

2. Go to settings

<img width="1243" height="881" alt="image" src="https://github.com/user-attachments/assets/fbe628ca-a562-4002-a1eb-ced407227914" />

3. goto secrets and variables/actions

<img width="1696" height="935" alt="image" src="https://github.com/user-attachments/assets/35260cc4-73a5-41ea-b7a3-09eff984142d" />


4. Click `new repository secret`
<img width="891" height="684" alt="image" src="https://github.com/user-attachments/assets/22812d48-91a5-45a7-b5d1-7b7bd4a992c8" />

5. Set it like so (`USER` = your email without `@kegs.org.uk`. e.g. jdoe_a16)
<img width="1089" height="556" alt="image" src="https://github.com/user-attachments/assets/45f6dbb3-46ed-485c-bba7-d7733733fa35" />

6. Then click add secret

7. Click `new repository secret` again

8. Set the value `PASS` to your KEGS email password. This is required for the script to be able to log in.

<img width="1076" height="582" alt="image" src="https://github.com/user-attachments/assets/fc68e8f1-b26e-4c20-847b-d4c05be54c3a" />

9. Click add secret

10. it should now work. But to check, go to actions:
<img width="1272" height="831" alt="image" src="https://github.com/user-attachments/assets/548adaf1-dacb-497c-a0d9-172122be09a1" />

11. go to pfp

<img width="1275" height="831" alt="image" src="https://github.com/user-attachments/assets/16145e3d-00e1-4078-a5c0-73b29907153a" />

12. it should say it has a workflow dispatch trigger. Click run workflow/run workflow

<img width="942" height="519" alt="image" src="https://github.com/user-attachments/assets/92f4da2b-6ad1-40b8-8b25-40fba5011256" />

13. It will take a few minutes. When it's done, it should give a green checkmark as the status (you may need to reload the page) - note that this does not necessarily mean that the pfp change has actually been successful.

14. To view check it has actually worked, open the result.jpg file and make sure it shows the myaccount.microsoft.com webpage with the new pfp.

Put your pfp images in the `pfps/` directory and one will be randomly picked each day.

You can edit the main.py script if you want different logic for choosing a pfp.
