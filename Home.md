# Welcome to the Solr-Encrypted-Search wiki!

### Use Case: How to enable search on a file/data after it is encrypted before it is stored in the search index. And also make the data not-visible in the search 

Let's assume we use Solr as as our Search Engine and we index 3 records into it,

`{`
	`"id": 1,`
	`"content": "This is a sample title with no data"`
`}, {`
	`"id": 2,`
	`"content": "I need to ecrypt my search data for privacy"`
`}, {`
	`"id": 3,`
	`"content": "This data is protected"`
`}`

But before we index let's do the schema like this,

`<field name="content" type="text_general_encrypt" indexed="true" stored="false" multiValued="false"/>`

` <fieldType name="text_general_encrypt" class="solr.TextField" positionIncrementGap="100">`
      `<analyzer type="index">`
        `<tokenizer class="solr.KeywordTokenizerFactory"/>`
      `</analyzer>`
      `<analyzer type="query">`
        `<tokenizer class="solr.KeywordTokenizerFactory"/>`
      `</analyzer>`
    `</fieldType>`

For the sake of simplicity let's use the encryption logic from this page, https://howtodoinjava.com/security/java-aes-encryption-example/
Credits to @Lokesh Gupta 

The code used is below,


`package net.codejava.encrypt;`

`import java.io.UnsupportedEncodingException;`
`import java.security.MessageDigest;`
`import java.security.NoSuchAlgorithmException;`
`import java.util.Arrays;`
`import java.util.Base64;`

`import javax.crypto.Cipher;`
`import javax.crypto.spec.SecretKeySpec;`

`//https://howtodoinjava.com/security/java-aes-encryption-example/`

`public class AES {`

	`private static SecretKeySpec secretKey;`
	`private static byte[] key;`

	`public static void setKey(String myKey) {`
		`MessageDigest sha = null;`
		`try {`
			`key = myKey.getBytes("UTF-8");`
			`sha = MessageDigest.getInstance("SHA-1");`
			`key = sha.digest(key);`
			`key = Arrays.copyOf(key, 16);`
			`secretKey = new SecretKeySpec(key, "AES");`
		`} catch (NoSuchAlgorithmException e) {`
			`e.printStackTrace();`
		`} catch (UnsupportedEncodingException e) {`
			`e.printStackTrace();`
		`}`
	`}`

	`public static String encrypt(String strToEncrypt, String secret) {`
		`try {`
			`setKey(secret);`
			`Cipher cipher = Cipher.getInstance("AES/ECB/PKCS5Padding");`
			`cipher.init(Cipher.ENCRYPT_MODE, secretKey);`
			`return Base64.getEncoder().encodeToString(cipher.doFinal(strToEncrypt.getBytes("UTF-8")));`
		`} catch (Exception e) {`
			`System.out.println("Error while encrypting: " + e.toString());`
		`}`
		`return null;`
	`}`

	`public static String decrypt(String strToDecrypt, String secret) {`
		`try {`
			`setKey(secret);`
			`Cipher cipher = Cipher.getInstance("AES/ECB/PKCS5PADDING");`
			`cipher.init(Cipher.DECRYPT_MODE, secretKey);`
			`return new String(cipher.doFinal(Base64.getDecoder().decode(strToDecrypt)));`
		`} catch (Exception e) {`
			`System.out.println("Error while decrypting: " + e.toString());`
		`}`
		`return null;`
	`}`

	`public static void main(String[] args) {`
		`final String secretKey = "ssshhhhhhhhhhh!!!!";`

		`String[] originalStringAry = "sample".split(" ");`

		`String finalEncryptedString = "";`

		`for (int i = 0; i < originalStringAry.length; i++) {`
			`String encryptedString = AES.encrypt(originalStringAry[i], secretKey);`
			`String decryptedString = AES.decrypt(encryptedString, secretKey);`
			`finalEncryptedString = finalEncryptedString + " " + encryptedString;`

		`}`
		`System.out.println(finalEncryptedString);`

	`}`
`}`
