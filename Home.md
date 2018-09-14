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


	public static void main(String[] args) {
		final String secretKey = "ssshhhhhhhhhhh!!!!";

		String[] originalStringAry = "This is a sample title with no data".split(" ");

		String finalEncryptedString = "";

		for (int i = 0; i < originalStringAry.length; i++) {
			String encryptedString = AES.encrypt(originalStringAry[i], secretKey);
			//String decryptedString = AES.decrypt(encryptedString, secretKey);
			finalEncryptedString = finalEncryptedString + " " + encryptedString;

		}
		System.out.println(finalEncryptedString);

	}
