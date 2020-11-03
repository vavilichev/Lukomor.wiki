## StorageBehaviorBase.Encrypt(string text)

Returns encrypted string.

This method encrypts text with password, salt and VIKey that presents at the top of [StorageBehaviorBase](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.cs) class. Encryption runs with Rijndael algorythm.

### Realization
```
protected string Encrypt(string plainText) {
   byte[] plainTextBytes = Encoding.UTF8.GetBytes(plainText);

   byte[] keyBytes = new Rfc2898DeriveBytes(password, Encoding.ASCII.GetBytes(salt)).GetBytes(256 / 8);
   var symmetricKey = new RijndaelManaged() {Mode = CipherMode.CBC, Padding = PaddingMode.Zeros};
   var encryptor = symmetricKey.CreateEncryptor(keyBytes, Encoding.ASCII.GetBytes(VIKey));

   byte[] cipherTextBytes;

   using (var memoryStream = new MemoryStream()) {
      using (var cryptoStream = new CryptoStream(memoryStream, encryptor, CryptoStreamMode.Write)) {
         cryptoStream.Write(plainTextBytes, 0, plainTextBytes.Length);
         cryptoStream.FlushFinalBlock();
         cipherTextBytes = memoryStream.ToArray();
         cryptoStream.Close();
      }

      memoryStream.Close();
   }

   return Convert.ToBase64String(cipherTextBytes);
}
```

---

What is [Encoding](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding?view=netcore-3.1)?<br>
What is [Rfc2898DeriveBytes](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.rfc2898derivebytes?view=netcore-3.1)?<br>
What is [RijndaelManaged](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.rijndaelmanaged?view=netcore-3.1)?<br>
What is [MemoryStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream?view=netcore-3.1)?<br>
What is [CryptoStream](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.cryptostream?view=netcore-3.1)?<br>