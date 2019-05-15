This document includes the information that we refer to map Summon Content Types or response fields to the corresponding reference types or fields. 
The Gem maps summon responded fields to RIS/Endnote/RefWorks tagged formats. 
# Mapping Summon Content Types/Fields to corresponding Reference types/fields

## Mapping Summon Content Types to corresponding Reference types

* **Summon Content Types**<br />  [The standard content types in the Summon index are defined in this](https://knowledge.exlibrisgroup.com/@api/deki/files/46051/Summon_Content_Types_Definitions_2016-10.xlsx?revision=1) 

* **RefWorks**<br /> [RefWorks Reference Types](http://www.refworks.com/refworks2/help/refworks2.htm#Reference_Types.htm) 
  Note: If a mapping is not found, will use "Generic" as the reference type.
      RT in the RefWorks mapping field specifies the content type. 
      e.g. RT Journal Article 

* **Tagged Endnote**<br />   [See Defining Reference Types](http://www.msg.ucsf.edu/agard/Software/EndNote%20X1/EndNote%20X1.app/Contents/Resources/EndNote%20X1%20Help/07Import/Creating_a_TaggedENImprtFl.htm)
Note: If a mapping is not found, will use "Generic" as the reference type.   
      %0 in the Endnote tagged field specifies the content type

* [RIS see Reference Type ](https://www.researcherid.com/resources/html/dsy5752-TRS.html) or [Supported Reference Types](https://www.researcherid.com/resources/html/dsy5752-TRS.html)
     https://github.com/aurimasv/translators/wiki/RIS-Tag-Map-(narrow)
    (RIS can be used to export Endnote, RefWorks or other citations) 
     RIS can be implemented to direct export Endnote 

Note: If a mapping is not found, will use "GEN" (The name of Generic in RIS tag) as the reference type.
     TY in the RIS mapping fields specifies the reference type

# Mapping tags (RefWorks/Endnote/RIS) with the Summon fields

* [See Summon Document Response Fields](https://developers.exlibrisgroup.com/summon/apis/searchapi/response/documents/) 

* [RefWorks Tagged Formats](http://www.refworks.com/rwathens/help/RefWorks_Tagged_Format.htm) 
     
* [see Endnote Tags and Corresponding fields](http://www.msg.ucsf.edu/agard/Software/EndNote%20X1/EndNote%20X1.app/Contents/Resources/EndNote%20X1%20Help/07Import/Creating_a_TaggedENImprtFl.htm)

* [RIS fields definition ](https://support.clarivate.com/Endnote/s/article/EndNote-Directions-for-implementing-EndNote-Direct-Export?r=12&other.CA_OpenACase_.getCommunityId=1&other.LiveAgentChatButton.getContact=1&ui-comm-runtime-components-aura-components-siteforce-qb.Quarterback.validateRoute=1&ui-communities-components-aura-components-forceCommunity-controller.ForceCommunityFeed.getModel=1&ui-communities-components-aura-components-forceCommunity-controller.Headline.getInitData=1&ui-communities-components-aura-components-forceCommunity-seoAssistant.SeoAssistant.getSeoData=1&ui-force-components-controllers-recordGlobalValueProvider.RecordGvp.getRecord=1&ui-self-service-components-controller.ArticleTopicList.getTopics=1&ui-self-service-components-controller.ArticleView.getArticleHeaderDetail=1&language=en_US) 
Or refer to the attached xls at the bottom of the page [En RIS document xls](https://support.clarivate.com/Endnote/s/article/EndNote-Directions-for-implementing-EndNote-Direct-Export?r=12&other.CA_OpenACase_.getCommunityId=1&other.LiveAgentChatButton.getContact=1&ui-comm-runtime-components-aura-components-siteforce-qb.Quarterback.validateRoute=1&ui-communities-components-aura-components-forceCommunity-controller.ForceCommunityFeed.getModel=1&ui-communities-components-aura-components-forceCommunity-controller.Headline.getInitData=1&ui-communities-components-aura-components-forceCommunity-seoAssistant.SeoAssistant.getSeoData=1&ui-force-components-controllers-recordGlobalValueProvider.RecordGvp.getRecord=1&ui-self-service-components-controller.ArticleTopicList.getTopics=1&ui-self-service-components-controller.ArticleView.getArticleHeaderDetail=1&language=en_US)


Other references:
1. [Endnote Direct Import](https://support.clarivate.com/Endnote/s/article/EndNote-Directions-for-implementing-EndNote-Direct-Export?r=12&other.CA_OpenACase_.getCommunityId=1&other.LiveAgentChatButton.getContact=1&ui-comm-runtime-components-aura-components-siteforce-qb.Quarterback.validateRoute=1&ui-communities-components-aura-components-forceCommunity-controller.ForceCommunityFeed.getModel=1&ui-communities-components-aura-components-forceCommunity-controller.Headline.getInitData=1&ui-communities-components-aura-components-forceCommunity-seoAssistant.SeoAssistant.getSeoData=1&ui-force-components-controllers-recordGlobalValueProvider.RecordGvp.getRecord=1&ui-self-service-components-controller.ArticleTopicList.getTopics=1&ui-self-service-components-controller.ArticleView.getArticleHeaderDetail=1&language=en_US)

2. [RIS format](https://www.researcherid.com/resources/html/dsy5752-TRS.html) 

3. **RefWorks**<br /> [RefWorks Direct Export](http://www.refworks.com/DirectExport.htm)<br />  Direct Import 
