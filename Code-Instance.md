## 1.JAVA版本AES加密方法：
    public final static String encrypt(String data,String key) {  
        try {  
            return byte2hex(encrypt(data.getBytes(), key));  
        } catch (Exception e) {  
        }  
        return null;  
    }  
    public static byte[] encrypt(byte[] src, String key) throws Exception {  
        Cipher cipher = Cipher.getInstance(AES);  
        SecretKeySpec securekey = new SecretKeySpec(key.getBytes(), AES);  
        cipher.init(Cipher.ENCRYPT_MODE, securekey);//设置密钥和加密形式  
        return cipher.doFinal(src);  
    }  

    public static String byte2hex(byte[] b) {  
        String hs = "";  
        String stmp = "";  
        for (int n = 0; n < b.length; n++) {  
            stmp = (java.lang.Integer.toHexString(b[n] & 0XFF));  
            if (stmp.length() == 1)  
                hs = hs + "0" + stmp;  
            else  
                hs = hs + stmp;  
        }  
        return hs.toUpperCase();  
    }  

## 2.授权接口Demo:
    public String testAuthorize(){
	    String timestamp = dateformet.format(new Date());
        String sign = MD5.MD5Encode(appId + timestamp + appKey ) ;
	        	
        JSONObject checkJSONObject = new JSONObject();
        checkJSONObject.put("appId", appId);
        checkJSONObject.put("sign", sign);
        checkJSONObject.put("loginName", "*****");
        checkJSONObject.put("password", "122233311");
        checkJSONObject.put("timestamp",timestamp );
        		  
        String encodContent = AESUtils.encrypt(checkJSONObject.toString(),"test12345678");
        Map<String,String> paramsMap = new HashMap<String,String>();
        paramsMap.put("requestBody", encodContent);
        String response =  HttpClientHelper.callMethod(localURL + "?requestBody="+encodContent, paramsMap);
        System.out.println(response );
    }