# STEPS

### 1. First Download cert which is a file with extension .cert 
### 2. Run the Following command to check if cert is already added or not

                          keytool -list -keystore "%JAVA_HOME%/jre/lib/security/cacerts"

### 3. Run the following command to add cert to Java security lib

     keytool -import -noprompt -trustcacerts -alias <AliasName> -file   <certificate> -keystore <KeystoreFile> 
    -storepass <Password>

**Note:** 
Give all the absolute path for the file [`<certificate>, <KeystoreFile>`]

### 4. To check if cert is added or not run the first command again and search your alias name in the given list

