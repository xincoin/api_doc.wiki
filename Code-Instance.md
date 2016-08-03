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

## 2.PHP版本AES加密方法：
    $key = '123456';
    $str = "xiaomalover";
    //设置编码为utf8
    header("Content-type:text/html;charset=utf-8");
    //原始内容
    echo "原始内容：", $str, "<br/>";
    //加密
    $aes = Aes::encrypt($str, $key);
    echo "加密后内容：", $aes, "<br/>";
    //解密
    $des = Aes::decrypt($aes, $key);
    echo "解密后：", $des, "<br/>";


    public static function encrypt($input, $key)
    {
        $size = mcrypt_get_block_size(MCRYPT_RIJNDAEL_128, MCRYPT_MODE_ECB);
        $input = self::pkcs5_pad($input, $size);
        $td = mcrypt_module_open(MCRYPT_RIJNDAEL_128, '', MCRYPT_MODE_ECB, '');
        $iv = mcrypt_create_iv(mcrypt_enc_get_iv_size($td), MCRYPT_RAND);
        mcrypt_generic_init($td, $key, $iv);
        $data = mcrypt_generic($td, $input);
        mcrypt_generic_deinit($td);
        mcrypt_module_close($td);
        //方式一：base64编码
        //$data = base64_encode($data);
        //方式二：转16进制并转大写
        $data = strtoupper(bin2hex($data));
        return $data;
    }
    
    private static function pkcs5_pad($text, $blocksize)
    {
        $pad = $blocksize - (strlen($text) % $blocksize);
        return $text . str_repeat(chr($pad), $pad);
    }
    
    public static function decrypt($sStr, $sKey)
    {
           $decrypted = mcrypt_decrypt(
               MCRYPT_RIJNDAEL_128,
               $sKey,
               //base64_decode($sStr), //加密后base64处理的，base64解码
               hex2bin(strtolower($sStr)), //加密后转16进制，变大写的，先转2进制，再转小写
               MCRYPT_MODE_ECB
           );
    
           $dec_s = strlen($decrypted);
           $padding = ord($decrypted[$dec_s - 1]);
           $decrypted = substr($decrypted, 0, -$padding);
           return $decrypted;
    }

## 3.授权接口Demo:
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