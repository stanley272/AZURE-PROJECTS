## 1. CONNECT TO JUMPBOX
    ssh -i "C:\path\to\your-private-key.pem" azureadmin@JUMPBOX_PUBLIC_IP

## 2. CONNECT FROM JUMPBOX TO APPLICATION VM
    ssh azureadmin@APP_PRIVATE_IP

## 3. CONNECT FROM APPLICATION VM TO DATABASE VM
    ssh azureadmin@DB_PRIVATE_IP

----->On the database VM, run this simple TCP listener

    python3 -c 'import socket; s=socket.socket(); s.setsockopt(socket.SOL_SOCKET,socket.SO_REUSEADDR,1); s.bind(("0.0.0.0",3306)); s.listen(); print("Database test listener running"); c,a=s.accept();     print("Connection from",a); c.close()' 


----->Now connect to the application VM from another jumpbox session

    ssh azureadmin@APP_PRIVATE_IP

    python3 -c 'import socket; s=socket.socket(); s.settimeout(5); s.connect(("DB_PRIVATE_IP",3306)); print("Database TCP connection successful"); s.close()'

## 4. TEST OUTBOUND INTERNET FILTERING
---->From VM-APP01, run

    curl -I https://www.microsoft.com


