SandBox 

The SandBox of PGMidi has the following naked URL = https://github.com/petegoodliffe/PGMidi/wiki/SandBox .

Let's see if the default WikiMarkup autocreates links, that can be referred to from anywhere? 
 
NakedUrl: yes

CamelCase: not

The lack of CamelCase support in this wiki motivates to enrich this wiki with an AutoLinkBookmarklet to fill in the gap.

Reasons for donating and supplying such a bookmarklet:

* Thank you to the helpful work of PGMidi
* More synergies for easier connecting the multiple contributions internally and webwide that refer to PGMidi   

Here is the BookMarklet aPG which we factor out to a new page, for 

* further testing and expanding the capabilities of this GitHubWiki plus
* demonstrating its usefulness for digesting and exploring PGMidi
 
<nowiki>
function aPG(){
  var WikiMap=['https://github.com/petegoodliffe/PGMidi/wiki/','http://google.com/search?q='],i,j,k,len,llen,link,linkpatt,linkText,linkTextArray=[],msg,myArray,node,txt,href,a,reg,span,lastLastIndex,textNodeXpath,textNodes;
  textNodeXpath='.//text()[not(ancestor::a)%20and%20not(ancestor::head)and%20not(ancestor::option)%20and%20not(ancestor::textarea)]';
textNodes=document.evaluate(textNodeXpath,document,null,XPathResult.UNORDERED_NODE_SNAPSHOT_TYPE,null);
  len=textNodes.snapshotLength;
  reg=/^\s+$/g;
  linkpatt=/\b(?:([a-z0-9äöü+]*(?:[A-ZÄÖÜ_+]|_)[a-z0-9äöü_+]*){2,})\b/g;
  for(i=0;i%3Clen;i++){
    node=textNodes.snapshotItem(i);
    txt=node.nodeValue;
    txt=txt.replace(reg,'');
    if(linkpatt.test(txt)){
      span=document.createElement('span');
      lastLastIndex=0;
      linkpatt.lastIndex=0;
      try{
        while(true){
          myArray=linkpatt.exec(txt);
          if(!myArray)
            break;
          link=myArray[0];
          linkTextArray=[link,'➜°','%20¹','%20²','%20³'];
          span.appendChild(document.createTextNode(txt.substring(lastLastIndex,myArray.index)));
          lastLastIndex=linkpatt.lastIndex;
          linkText=myArray[1];
          link=myArray[0];
          llen=link.length;
          if(link.substring(0,2)==''&&link.substring(llen-2,llen)==''){
            link=link.substring(2,llen-2);
          }
          for(j=0;j%3CMath.min(WikiMap.length,linkTextArray.length);j++){
            href=WikiMap[j]+link;
            a=document.createElement('a');
            a.setAttribute('href',href);
            a.appendChild(document.createTextNode(linkTextArray[j]));
            span.appendChild(a);
          }
        }
        span.appendChild(document.createTextNode(txt.substring(lastLastIndex)));
        node.parentNode.replaceChild(span,node);
      }
      catch(e){
        alert(e);
      }
    }
  }
}
aPG();
</nowiki>