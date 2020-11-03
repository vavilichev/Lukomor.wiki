## StorageBehaviorBase.Decrypt(string encryptedText)

Returns decrypted string.

This method decrypts text with password, salt and VIKey that presents at the top of [StorageBehaviorBase](https://github.com/vavilichev/UnityCodeArchitecture/wiki/StorageBehaviorBase.cs) class. Decryption runs with Rijndael algorythm.

### Realization
```
protected string Decrypt(string encryptedText) {
   try {
      byte[] cipherTextBytes = Convert.FromBase64String(encryptedText);

      byte[] keyBytes = new Rfc2898DeriveBytes(password, Encoding.ASCII.GetBytes(salt)).GetBytes(256 / 8);
      var symmetricKey = new RijndaelManaged() {Mode = CipherMode.CBC, Padding = PaddingMode.None};

      var decryptor = symmetricKey.CreateDecryptor(keyBytes, Encoding.ASCII.GetBytes(VIKey));
      var memoryStream = new MemoryStream(cipherTextBytes);
      var cryptoStream = new CryptoStream(memoryStream, decryptor, CryptoStreamMode.Read);
      byte[] plainTextBytes = new byte[cipherTextBytes.Length];

      int decryptedByteCount = cryptoStream.Read(plainTextBytes, 0, plainTextBytes.Length);
      memoryStream.Close();
      cryptoStream.Close();
      return Encoding.UTF8.GetString(plainTextBytes, 0, decryptedByteCount).TrimEnd("\0".ToCharArray());
   }
   catch {
      return encryptedText;
   }
}
```

---

What is [Convert](https://docs.microsoft.com/en-us/dotnet/api/system.convert?view=netcore-3.1)?<br>
What is [Rfc2898DeriveBytes](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.rfc2898derivebytes?view=netcore-3.1)?<br>
What is [RijndaelManaged](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.rijndaelmanaged?view=netcore-3.1)?<br>
What is [MemoryStream](https://docs.microsoft.com/en-us/dotnet/api/system.io.memorystream?view=netcore-3.1)?<br>
What is [CryptoStream](https://docs.microsoft.com/en-us/dotnet/api/system.security.cryptography.cryptostream?view=netcore-3.1)?<br>
What is [Encoding](https://docs.microsoft.com/en-us/dotnet/api/system.text.encoding?view=netcore-3.1)?<br>