# This document is related with the external library installation in Pycharm using pip install.

You may face the following issue while installing library like flask / Streamlit etc.

**+ CategoryInfo : ObjectNotFound: (Streamlit:String) [ ], CommandNotFoundException** 

 **+ FullyQualifiedErrorID : CommandNotFoundException**

![WhatsApp Image 2022-12-24 at 1 56 28 AM](https://user-images.githubusercontent.com/68146707/209422254-162830a9-f3c4-4cd3-b2e6-1ed96a32b67c.jpeg)

**Reason:** This error happens because windows operating system prevents the access of libraries from external sources (Internet). Hence in order to resolve this problem, we can change the settings of windows powershell.

Steps:

1. Goto windows search bar and search for windows powershell

![image](https://user-images.githubusercontent.com/68146707/209422503-b7fcae8c-9d12-4047-ad2b-e14be8481bcb.png)

2. Run as administrator

![image](https://user-images.githubusercontent.com/68146707/209422508-c3a33212-b64c-40c2-9c26-e9f241b6724d.png)

3. type `Set-ExecutionPolicy RemoteSigned`

![WhatsApp Image 2022-12-24 at 8 46 32 AM](https://user-images.githubusercontent.com/68146707/209422584-5847b8bf-b00d-4d06-bf1c-1ed62c9cfb01.jpeg)

4. type 'Y'

5. Restart your system.

6. Run your Pycharm again and install library. **(Hope your issue has been solved)**

# Another Case

Already installed the streamlit library successfully but still getting issue while running your streamlit program using command

 `streamlit run app.py`

then use command

 `py -m streamlit run app.py`

hope it will work for you.
