* 诊所API 目录：
* 1.获取导航
* 2.获取文章列表
* 3.获取文章详情

****************************************************

## 1.获取导航
    Http协议地址：http://clinic.coolkeji.com/api/nav
    方法：GET
    传入参数：appid
    返回数据：
    格式：JSON
    result: 0 正常 1 appid错误
    备注：如果type为6（网页超链接），则会有url字段
    示例：
    {
     "result": 0,
     "data": [
        {
	  "id": "48",
	  "name": "院所介紹",
	  "icon": "http://clinic.coolkeji.com/assets/images/mobile/ysjs.png",
	  "type": "1"
	 },
	 {
	   "id": "112",
	   "name": "整達情報",
	   "icon": "http://clinic.coolkeji.com/assets/images/mobile/zdqb.png",
	   "type": "6",
	   "url": "http://www.psbeauty.com.tw/"
	  }
	]
  }
## 2.获取文章列表
      Http协议地址：http://clinic.coolkeji.com/api/essaylist
      方法：GET
      传入参数：navid
      返回数据：
      格式：JSON
      result: 0 正常 1 navid错误
       示例：
    {
       "result": 0,
       "data": 
       [
          {
  	    "id": "38",
  	    "title": "新機登場預告-Ultherapy 極線音波拉提",
  	    "summary": "即將全新引進唯一通過美國FDA認可，採非侵入式拉提治療、無傷",
  	    "thumbnail": [
                {
                    "src": "/uploads/image/20150510/20150510122713_40889.jpg"
                }
            ]
          },
          {
  	    "id": "37",
  	    "title": "教您如何辨別肉毒桿菌素真偽",
  	    "summary": "肉毒桿菌素在醫美療程中非常普遍  但最近媒體報導坊間出現了非",
  	    "thumbnail": [
                {
                    "src": "/uploads/image/20150510/20150510122713_40889.jpg"
                }
            ]
          }
       ]
     }
## 3. 获取文章详情
    Http协议地址：http://clinic.coolkeji.com/api/essay
    方法：GET
    传入参数：essayid
    返回数据：
    格式：JSON
    result: 0 正常 1 essayid错误
    示例：
    {
       "result": 0,
       "data": 
         {
  	  "id": "38",
  	  "navid": "53",
  	  "title": "新機登場預告-Ultherapy 極線音波拉提",
  	  "summary": "即將全新引進唯一通過美國FDA認可，採非侵入式拉提治療、無傷",
  	  "text": "...",
  	  "thumbnail": "[{\"src\":\"\\/uploads\\/image\\/20150510\\/20150510122713_40889.jpg\"}]"
  	}
     }