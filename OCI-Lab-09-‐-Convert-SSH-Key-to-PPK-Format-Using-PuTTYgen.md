### Convert SSH Key to PPK Format Using PuTTYgen

A PPK (PuTTY Private Key) file is a private key format used by PuTTY and related tools to establish secure SSH connections.

In OCI, you may download an SSH private key in OpenSSH format. To connect to a Linux compute instance using PuTTY on Windows, you can convert the downloaded private key into .ppk format using PuTTY Key Generator (PuTTYgen).

**Step 1: Open PuTTYgen**

Launch PuTTY Key Generator (PuTTYgen) on your Windows system.

Under Actions, locate the option Load an existing private key and click Load.

<img width="638" height="452" alt="lab9" src="https://github.com/user-attachments/assets/ac286e66-97fa-4b9b-b190-641018e8ea46" />




**Step 2: Import the Existing Private Key**

Browse to the location where you saved the private key downloaded from OCI.

Select the private key file. If the file does not appear, change the file type filter in the Open dialog to display all files.

After selecting the key, click Open.

PuTTYgen imports the OpenSSH private key and displays a confirmation message indicating that the key was successfully imported.

Click OK to continue.

<img width="636" height="457" alt="2" src="https://github.com/user-attachments/assets/c4fc130c-c04e-4b88-b1c7-cc5db1965182" />



**Step 3: Save the Key in PPK Format**

After the key has been imported successfully, click Save private key.

If prompted about saving the key without a passphrase, review the security warning and set a passphrase if appropriate. A passphrase provides additional protection for the private key file.

Save the key with a suitable name, for example:

Flipkart_Server_1.ppk

Ensure that the file is saved in a secure location.

<img width="636" height="455" alt="3" src="https://github.com/user-attachments/assets/d304c3e7-2329-4ae4-a906-bfcfb71d20b6" />
