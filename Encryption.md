FLutter and Firebase Encryption 

This is how user-sensitive data such as email, name, location, etc is encrypted before being stored in Firebase Firestore using AES-256 encryption. 

Dependances needed is the called: encrypt and the version is 5.0.1
should look like this
   dependances:
     encrypt: ^5.0.1

make a file in services for your encryption logic
In that file:
make your class and make your final key of 32 characters
make a length called iv as a start where the encryption takes place
make your class take a string and encrypt it using your key and length of that 
once it has that you also need a way to decrypt it
make another static to decrypt for future data reading
Make sure your key is stored safely and avoid committing it to source control

Use case:
final encryptedName = await EncryptionService.encrypt(displayName);

Fields encrypted are email, name, location



