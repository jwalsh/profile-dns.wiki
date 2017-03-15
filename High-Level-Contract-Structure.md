**High Level Contract Structure** 

# Old-School Machinable Readable Markup of Natural Language Documents

Below are some high level approaches to identifying contract structure via markup of content blocks that exist in the form of a narrative, natural language file.  



```

<contract>

<contract-front>

<contract-uid>   
  <contract-name></contract-name>   
  <contract-oid></contract-oid>   
  <contract-endpoint></contract-endpoint>   
</contract-object> 

       <party-block>   
         <party-name></party-name>   
         <party-oid></party-oid>   
         <party-endpoint></party-endpoint>    
       </party-block> {repeat for each party}

</contract-front>


<contract-body> 

<section> 
Section 1 – Definitions
<Definition>
<Defined>word</Defined>means this and that...</Definition> {repeat for each defined word and definition}
</section> 

<section> 
Section 2 – Interpretation
For the avoidance of doubt, this Public License does not, and shall not be interpreted to...
</section>

</contract-body>


<contract-back>

 <signature-block>
    <party></party>
    <date></date>
    <signature></signature>
</signature-block> {repeat for each party}

 </contract-back>


 </contract>
``` 


# Next Gen: Human Readable Content of Structured Data Objects

Ideally, contracts and other legal instruments can be expressed in usable ways through service interfaces as structured data, for example accessible via REST APIs in JSON format.  

By using structured data to identify actors, actions and key use cases it may be possible to unleash basic computational processes to reveal uniquely descriptive and predictive views of the business activities described by and inextricably linked to each contract. Access to reality-based, data-driven descriptive models of business activities has the effect of opening new insights, understanding and the power to more accurately predict the consequences of taking - or refraining from - actions.   

The form of legal prose and narrative structural style traditionally used for contracts is incompatible with reality-mining and prevents access to the otherwise transformative value available from applying computational methods.  These fundamental obstacles and systemic impediments to progress can be overcome through a very small amount of effort on a few few of the right things before finalizing a contracts in order to augment the legal prose with structured data.  A layer of structured data that is intentionally crafted for software based identification, tracking and reporting is missing and can be included with relative ease given that all modern contracts are now created and exist in electronic form, typically as network-accessible files.  Using formats like JSON, contract content can include key information intentionally structured for machine readability, automated workflows, integrations with other applications and services and therefore can benefit from the application of data science.  

Key legal information that would be top candidates for regularized expression as structured data includes the named legal parties, the key defined transactions and the most important transitions points that change the rights and obligations of parties.  By rendering this information in a machine processable format the intelligence and knowledge about core business relations and activity can be a computationally usable asset.    I see no reason the same kinds of new value automation, connectivity and data science have made available to other business and professional practices.  achieve computational contracts  all content and metadata of contracts or other legal instruments were **version controlled** and  
* **content of contracts were encapsulated as data objects** at the level of legal "clauses" (aka "sections" or "provisions") typically collected under a common title header and consisting of one or more paragraphs of natural language legal content;
* **parties to contracts were uniquely identifiable** in or correctly associated with each "clause" in which they are directly named or necessarily linked in a way very comparable to correctly associating identified actors with each action the actor takes or that impacts the actor (eg resulting in a notice or changing the permissions or other state of the actor);
* **key rights and obligations were uniquely identifiable** and correctly associated with each "party" and "clause" to which the right or obligation is explicitly or necessarily connected;
* **key transactions, exchanges or other interactions, actions or other activity were uniquely identifiable**  and correctly associated with each "party" "clause" "right" or "obligation"  to which the activity is explicitly or necessarily connected;
* **the key data subject to rules of the contract** or upon which the contract depends, were uniquely identifiable  and correctly associated with each "party" "clause" "right" "obligation" or "activity" to which the data is necessarily and primarily connected for purposes of the contract; and
* **the contract objects were accessible through APIs and at endpoints defined by the contract** or other law.

## Possible approaches:

* Best I've discovered searching again with a fresh eye tonight is a young lawyer in SF named Karl S. Kronenberger - check out his riff on a controlled, limited natural language for contracts to wrangle the content into computable shape for expression as JSON:  https://github.com/anseljh/simplified-contract-english and a nice hack right here: https://github.com/anseljh/ca-pbc-docs (and he is startign to point toward a general lingua-contracta for webwrap terms here: https://www.krinternetlaw.com/news/article-detail/essential-elements-for-website-terms-conditions)

 * The other very good (and more "official") references to this approach I remembered tonight is part of federal gov't open data policy, describing how new transparency/reporting rules should be applied to federal contracts in the future (hard to know whether or how much of this will survive the current transition): https://project-open-data.cio.gov/federal-awards-faq/ and https://github.com/project-open-data/project-open-data.github.io/edit/master/federal-awards-faq.md

### Following are some technical oriented resorources pointing the direction of using JSON (or similar) for structured expression of legal terms


* Document Oriented Elastic Search: https://www.elastic.co/guide/en/elasticsearch/guide/current/_document_oriented.html

* ContractCode Tools: https://github.com/jndewey/cctools and http://contractcode.io (kinda links contract clause id to BSON and JSON objects)

* Janus for expressing verifiable service contracts with JSON and Closure: https://github.com/gga/json-path
Example: https://github.com/gga/janus/blob/master/src/janus/verify.clj
Json Path implementation that janus uses: https://github.com/gga/json-path

* JSON Schema: A Media Type for Describing JSON Documents: http://json-schema.org/latest/json-schema-core.html

* Example of clause libraries: http://us.practicallaw.com/9-518-4339 and
