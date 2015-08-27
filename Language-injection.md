# Language injection
BashSupport supports language injection into strings and heredoc elements. 

## Further information
- <a href="https://www.jetbrains.com/idea/help/using-language-injections.html">IntelliJ's online help</a>.

## Setting the injected language
You can either temporarily inject a language using IntelliJ's default action. In this case the injected language will be lost once you delete the element or close the file.

To keep the injected language persistently, you can use a comment `#language=LANGUAGE`. 

<pre>
#language=JSON
export JSON="
  {\"message\": \"Bash is great :)\"}
"</pre>

<pre>
#language=JSON
cat &lt;&lt;EOF
  {
     "id": "abc", 
     "message": "Bash is great :)"
  }
EOF</pre>