# How to use Indeed-API

## NuGet Published Package
https://www.nuget.org/packages/Indeed-API_Mynul_Ahmed/1.0.0

## Dependencies
Newtonsoft.Json 11.0.2
https://www.nuget.org/packages/Newtonsoft.Json/

## Sample Code
            IndeedSearchEngine indeedSearchEngine = new IndeedSearchEngine(
                "http://api.indeed.com/ads/apisearch");
            indeedSearchEngine.Apikey = "Your_Indeed_Publisher_Id";
            indeedSearchEngine.City = "akron, oh";
            indeedSearchEngine.Country = "us";
            indeedSearchEngine.Radius = "25";
            indeedSearchEngine.Ip = "1.2.3.4";
            indeedSearchEngine.Keyword = "C#";
            indeedSearchEngine.Pageno = 0;
            indeedSearchEngine.Pagesize = 500;
            indeedSearchEngine.Sort = "";
            indeedSearchEngine.Useragent = "Mozilla/%2F4.0(Firefox)&v=2";

            var searchResultModel = new SearchResultModel();
            searchResultModel.Jobs = indeedSearchEngine.Search().results;
