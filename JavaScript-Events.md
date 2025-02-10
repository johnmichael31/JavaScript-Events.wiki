<html>
<body>
<!--StartFragment--><html><head></head><body><p>Sure! Let’s go deeper into <strong>HTML events</strong> and how they work.</p>
<h3><strong>What is an Event in HTML?</strong></h3>
<p>An event is an action that occurs in the browser, usually triggered by the user. Events allow us to execute JavaScript code in response to user interactions like clicking a button, moving the mouse, typing in a text box, and more.</p>
<hr>
<h2><strong>Common HTML Events Explained with Examples</strong></h2>
<h3><strong>1. <code inline="">onchange</code> Event</strong></h3>
<p>🔹 <strong>When it fires?</strong></p>
<ul>
<li>Triggers when the value of an input, select, or textarea element is changed and the focus moves away.</li>
</ul>
<p>🔹 <strong>Example: Detect changes in a dropdown list</strong></p>
<pre><code class="language-html">&lt;select onchange="alert('Selection changed!')"&gt;
    &lt;option value="1"&gt;Option 1&lt;/option&gt;
    &lt;option value="2"&gt;Option 2&lt;/option&gt;
&lt;/select&gt;
</code></pre>
<p>🔹 <strong>Use Case:</strong></p>
<ul>
<li>Detect user input in forms.</li>
<li>Automatically update data based on selection.</li>
</ul>
<hr>
<h3><strong>2. <code inline="">onclick</code> Event</strong></h3>
<p>🔹 <strong>When it fires?</strong></p>
<ul>
<li>When a user clicks on an HTML element.</li>
</ul>
<p>🔹 <strong>Example: Display a message when a button is clicked</strong></p>
<pre><code class="language-html">&lt;button onclick="alert('Button clicked!')"&gt;Click Me&lt;/button&gt;
</code></pre>
<p>🔹 <strong>Use Case:</strong></p>
<ul>
<li>Button clicks in web applications.</li>
<li>Submitting forms, opening modals, toggling elements.</li>
</ul>
<hr>
<h3><strong>3. <code inline="">onmouseover</code> Event</strong></h3>
<p>🔹 <strong>When it fires?</strong></p>
<ul>
<li>When the user moves the mouse over an element.</li>
</ul>
<p>🔹 <strong>Example: Change background color on hover</strong></p>
<pre><code class="language-html">&lt;div onmouseover="this.style.backgroundColor='yellow'" 
     style="width: 200px; height: 50px; border: 1px solid black;"&gt;
     Hover over me
&lt;/div&gt;
</code></pre>
<p>🔹 <strong>Use Case:</strong></p>
<ul>
<li>Highlighting elements.</li>
<li>Showing tooltips.</li>
</ul>
<hr>
<h3><strong>4. <code inline="">onmouseout</code> Event</strong></h3>
<p>🔹 <strong>When it fires?</strong></p>
<ul>
<li>When the mouse pointer leaves an element.</li>
</ul>
<p>🔹 <strong>Example: Reset background color</strong></p>
<pre><code class="language-html">&lt;div onmouseout="this.style.backgroundColor='white'" 
     style="width: 200px; height: 50px; border: 1px solid black; background-color: lightgray;"&gt;
     Move your mouse away
&lt;/div&gt;
</code></pre>
<p>🔹 <strong>Use Case:</strong></p>
<ul>
<li>Animations, hover effects.</li>
</ul>
<hr>
<h3><strong>5. <code inline="">onkeydown</code> Event</strong></h3>
<p>🔹 <strong>When it fires?</strong></p>
<ul>
<li>When a key is pressed on the keyboard.</li>
</ul>
<p>🔹 <strong>Example: Log key presses in the console</strong></p>
<pre><code class="language-html">&lt;input type="text" onkeydown="console.log('Key pressed!')"&gt;
</code></pre>
<p>🔹 <strong>Use Case:</strong></p>
<ul>
<li>Detecting user input in search bars.</li>
<li>Handling keyboard shortcuts.</li>
</ul>
<hr>
<h3><strong>6. <code inline="">onload</code> Event</strong></h3>
<p>🔹 <strong>When it fires?</strong></p>
<ul>
<li>When the page has fully loaded.</li>
</ul>
<p>🔹 <strong>Example: Show an alert when the page loads</strong></p>
<pre><code class="language-html">&lt;body onload="alert('Page loaded successfully!')"&gt;
</code></pre>
<p>🔹 <strong>Use Case:</strong></p>
<ul>
<li>Running scripts after the page loads.</li>
<li>Preloading animations or data.</li>
</ul>
<hr>
<h2><strong>Using JavaScript Event Listeners Instead of Inline Events</strong></h2>
<p>While inline event handlers work, it’s better to use <strong>JavaScript event listeners</strong> because they separate HTML and JavaScript for better code organization.</p>
<p>🔹 <strong>Example: Add a click event using JavaScript</strong></p>
<pre><code class="language-html">&lt;button id="myButton"&gt;Click Me&lt;/button&gt;

&lt;script&gt;
    document.getElementById("myButton").addEventListener("click", function() {
        alert("Button clicked!");
    });
&lt;/script&gt;
</code></pre>
<p>✅ <strong>Why use event listeners?</strong></p>
<ul>
<li>Allows multiple events on the same element.</li>
<li>Cleaner and more maintainable code.</li>
</ul>
<hr>
<h2><strong>Summary of Events</strong></h2>

Event | Description
-- | --
onchange | Fires when an input/select element is changed
onclick | Fires when an element is clicked
onmouseover | Fires when the mouse enters an element
onmouseout | Fires when the mouse leaves an element
onkeydown | Fires when a key is pressed
onload | Fires when the page is fully loaded


<p>Would you like a real-world example combining multiple events? 🚀</p></body></html><!--EndFragment-->
</body>
</html>
