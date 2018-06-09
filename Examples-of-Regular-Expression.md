## How to Extract Time Representations with Regular Expressions
1. Preprocessing
2. Matching Regular Expression 
3. Apply Time information

### Preprocessing(전처리)
     *
### Korean(한국어)
     * 


### English(영어)
     * on May 4 at 3:50 p.m


<pre><code>regex = "(january|february|march|april|may|june|july|august|september|october|november|december) ([1-3]?[0-9]) ([1]?[0-9]):([0-5]?[0-9]) (a.m.|p.m.|am|pm)";
if (checkExtract1(searchTarget, regex)) 
return true;</code></pre>
