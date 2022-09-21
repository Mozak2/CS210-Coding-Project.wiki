
Algorithms and data Structures I project
•   The aim of the project is to find two English sentences whose SHA-256 hash is as close as possible
•   Create a method that will generate sentences and compare them
•   Limitations:  Must be a sentence that reads as a grammatically and semantically valid sentence 
Punctuation must be correct, start with a capital letter, end with a full-stop exclamation mark
•   No more than 10 words long
 
 
Example
‘‘‘javascript
public static String sha256(String input) {
        try {
            MessageDigest mDigest = MessageDigest.getInstance("SHA-256");
            byte[] salt = "CS210+".getBytes("UTF-8");
            mDigest.update(salt);
            byte[] data = mDigest.digest(input.getBytes("UTF-8"));
            StringBuffer sb = new StringBuffer();
            for (int i = 0; i < data.length; i++) {
                sb.append(Integer.toString((data[i] & 0xff) + 0x100, 16).substring(1));
            }
            return sb.toString();
        } catch (Exception e) {
            return (e.toString());
        }
    }
‘‘‘