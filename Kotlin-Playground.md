<!DOCTYPE html>
<html>
<head>
<style>
.democlass {
    color: red;
}
</style>
<script src="https://unpkg.com/kotlin-playground@1" data-selector=".kotlin-code"></script>
</head>
<body>

<button onclick="myFunction()">Submit Args</button>

<script>
function myFunction() {
    document.getElementsById("arguments")[0].setAttribute("args", "Hello Kotlin"); 
}
</script>
<input id="arguments" args="BartSimpson" type="text" placeholder="Program arguments" value="Dave">
<div class="entry-content">
<pre class="kotlin-code"  style="visibility: hidden; padding: 36px 0;">
fun main(args: Array&lt;String&gt;) {
    if (args.size == 0) {
        println("Please provide a name as a command-line argument")
        return
    }
    println("Hello, ${args[0]}!")
}
</pre>

</body>
</html>
