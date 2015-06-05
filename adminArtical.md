 **请求URL**  
    
    http://101.200.229.135:8080/api/admin/artical

 **字段说明** 
 
    字段分为显示和保存两部分。
    保存字段会有一些关联实体的id，显示字段会把一些关联实体的内容扁平化显示。

 **显示字段**  

    id:id
    menu {
        id
        name
        description
    }
    title:标题
    source:来源
    sourceLink:来源链接
    author:作者
    keywords:关键字
    description:描述
    content:富文本，内容
    mainPic:主图 {
        id
        url
    }
    thumbnails:缩略图
    pics：轮播图
    hits:点击数
    
@JsonIgnore
	private String menuid;
	private String title;
	private String source;
	private String sourceLink;
	private String author;
	private String keywords;
	private String description;
	private String content;
	@JsonIgnore
	private MultipartFile mainPicFile;
	private MediaContentDto mainPic;
	@JsonIgnore
	private MultipartFile thumbnailsFile;
	private MediaContentDto thumbnails;
	private int hits;
	@JsonIgnore
	private MultipartFile[] picFiles;
	private Set<MediaContentDto> pics;
        

 **传参字段** 

    id:id
    menuid:栏目id
    title:标题
    source:来源
    sourceLink:来源链接
    author:作者
    keywords:关键字
    description:描述
    content:富文本，内容
    mainPicFile:input type=file
    thumbnailsFile:input type=file
    picFiles:轮播图 input type=file name=一样的name
    hits:点击数

 **返回示例**

    {
    "result": {
        "totalCount": 1,
        "totalPages": 1,
        "page": 0,
        "size": 8,
        "result": [
            {
                "id": "404040e64db7f302014db7f311720000",
                "menu": null,
                "title": "first artical",
                "source": null,
                "sourceLink": null,
                "author": "Tim",
                "keywords": null,
                "description": null,
                "content": "test content",
                "mainPic": null,
                "thumbnails": null,
                "hits": 0,
                "pics": []
            }
        ]
    },
    "status": "OK"
    } 