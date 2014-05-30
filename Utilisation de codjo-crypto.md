### Encryptage

```
StringEncrypter encrypter = new StringEncrypter("cle-de-myapp");
String encrypted = stringEncrypter.encrypt("mon-password");
```

### Décryptage

```
StringEncrypter encrypter = new StringEncrypter("cle-de-myapp");
String decrypted = stringEncrypter.decrypt(encrypted);
```

### Spécification d'une clé de cryptage par défaut dans l'IHM

```
CryptWindow cryptWindow = new CryptWindow();
cryptWindow.setKey("thiskey");
```

### Notes

* La clé ne doit pas contenir d'accents ni d'autres caractères spéciaux
