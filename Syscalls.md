<html>
<body>
<h1>OpenDOS Syscalls Documentation (not implemented yet)</h1>
<h2>Overview</h2>
<p>System calls (syscalls) in OpenDOS provide a controlled interface for user-space programs to request services from the kernel. They allow interaction with standard devices and system functions without giving direct access to kernel memory or hardware.</p>
<hr>
<h2>Syscall Numbers</h2>

Number | Name | Description
-- | -- | --
0 | SYS_INPUT | Read input from standard input (keyboard).
1 | SYS_PRINT | Write a string to standard output (screen).
2 | SYS_PRINTERR | Write a string to standard error (screen, red text).
5 | SYS_EXIT | Terminate the current program.


<blockquote>
<p>⚠️ Note: Numbers are fixed and must be used by programs to request the correct service.</p>
</blockquote>
<hr>
<h2>Usage</h2>
<h3>General Structure</h3>
<pre><code class="language-c">#include "syscalls.h"

uint32_t handle_syscall(uint32_t number, uint32_t arg1);
</code></pre>
<ul>
<li>
<p><code inline="">number</code> — syscall number.</p>
</li>
<li>
<p><code inline="">arg1</code> — argument, usually a pointer to a string or buffer, or a return code.</p>
</li>
</ul>
<hr>
<h3>Example: Printing Text</h3>
<pre><code class="language-c">handle_syscall(SYS_PRINT, (uint32_t)"Hello, OpenDOS!\n");
handle_syscall(SYS_PRINTERR, (uint32_t)"Error message!\n");
</code></pre>
<ul>
<li>
<p><code inline="">SYS_PRINT</code> prints normally.</p>
</li>
<li>
<p><code inline="">SYS_PRINTERR</code> prints in red using ANSI escape codes.</p>
</li>
</ul>
<hr>
<h3>Example: Reading Input</h3>
<pre><code class="language-c">uint32_t c = handle_syscall(SYS_INPUT, 0);
// c contains the ASCII code of the pressed key
</code></pre>
<hr>
<h3>Example: Exiting a Program</h3>
<pre><code class="language-c">handle_syscall(SYS_EXIT, 0);
</code></pre>
<hr>
<h2>Implementation Notes</h2>
<ol>
<li>
<p>All syscalls are handled by <code inline="">handle_syscall()</code> in <code inline="">syscall.c</code>.</p>
</li>
<li>
<p>Strings are printed using <code inline="">k_printf()</code>, which supports ANSI escape codes for colored output.</p>
</li>
<li>
<p><code inline="">SYS_PRINTERR</code> outputs text in red by wrapping the string with <code inline="">\x1b[31m</code> ... <code inline="">\x1b[0m</code>.</p>
</li>
<li>
<p>Future syscalls can be added by extending the <code inline="">switch</code> statement in <code inline="">handle_syscall()</code> and assigning a new number.</p>
</li>
</ol>
</body>
</html>