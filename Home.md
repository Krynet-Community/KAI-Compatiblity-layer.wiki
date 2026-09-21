Welcome to the KAI-Compatiblity-layer wiki!
<html><head></head><body><h1>Krynet Compat — Maintainer Wiki</h1><blockquote><p><strong>Krynet Compat</strong> is a community-maintained Java compatibility layer for unofficial Krynet clients, ports, integrations, experiments, and tooling.</p><p>This wiki is the maintainer's reference for understanding the codebase, making changes safely, adding platform support, debugging problems, and keeping downstream clients compatible.</p></blockquote><hr><h2>Start Here</h2><p>If you are new to the repository, read these in order:</p><ol><li><p><strong><a>Repository Map</a></strong></p></li><li><p><strong><a>Architecture</a></strong></p></li><li><p><strong><a>Where Do I Make This Change?</a></strong></p></li><li><p><strong><a>Adding or Changing an API</a></strong></p></li><li><p><strong><a>Backend Development</a></strong></p></li><li><p><strong><a>Testing</a></strong></p></li><li><p><strong><a>Releases and Versioning</a></strong></p></li></ol><p>If you already know the project and just need to fix something, start with <strong><a>Where Do I Make This Change?</a></strong>.</p><hr><h1>1. What This Project Is</h1><p>Krynet Compat is a <strong>Java source compatibility layer</strong>.</p><p>It gives community clients a common API for functionality that otherwise has to be implemented separately for each operating system.</p><p>Conceptually:</p><pre><code class="language-text">                         COMMUNITY CLIENT
                                │
                                ▼
                     ┌────────────────────┐
                     │    PUBLIC API      │
                     │                    │
                     │ Graphics           │
                     │ Network            │
                     │ Storage            │
                     │ Filesystem         │
                     │ Clipboard          │
                     │ Events             │
                     │ Window             │
                     └─────────┬──────────┘
                               │
                               ▼
                     ┌────────────────────┐
                     │   INTERNAL LAYER   │
                     │                    │
                     │ Platform detection │
                     │ Backend selection  │
                     │ Runtime state      │
                     │ Dispatch           │
                     └─────────┬──────────┘
                               │
             ┌─────────────────┼─────────────────┐
             ▼                 ▼                 ▼
         Windows             Linux             macOS
             │                 │                 │
             └─────────────────┼─────────────────┘
                               │
                         Android / iOS
</code></pre><p>The client asks:</p><blockquote><p><strong>"What capability do I need?"</strong></p></blockquote><p>Compat handles:</p><blockquote><p><strong>"How does this platform provide that capability?"</strong></p></blockquote><p>That separation is the central design principle.</p><hr><h1>2. What Compat Is Not</h1><p>Compat is <strong>not</strong>:</p><ul><li><p>a standalone Krynet client</p></li><li><p>a replacement Java runtime</p></li><li><p>a virtual machine</p></li><li><p>Wine</p></li><li><p>an operating system</p></li><li><p>a remote service</p></li><li><p>an automatic security layer</p></li><li><p>a guarantee that every platform behaves identically</p></li></ul><p>It is source code that community software incorporates and compiles as part of the client.</p><hr><h1>3. Repository Map</h1><p>The important source structure is:</p><pre><code class="language-text">compat/
└── community/krynet/compat/
    │
    ├── Compat.java
    ├── Krynet.java
    ├── Platform.java
    ├── Application.java
    ├── Window.java
    │
    ├── graphics/
    │   └── Graphics.java
    │
    ├── network/
    │   └── Network.java
    │
    ├── storage/
    │   └── Storage.java
    │
    ├── filesystem/
    │   └── FileSystem.java
    │
    ├── clipboard/
    │   └── Clipboard.java
    │
    ├── events/
    │   └── Events.java
    │
    ├── internal/
    │   ├── Backend.java
    │   ├── BackendRegistry.java
    │   ├── PlatformDetector.java
    │   └── RuntimeState.java
    │
    └── backend/
        ├── windows/
        ├── linux/
        ├── macos/
        ├── android/
        └── ios/
</code></pre><p>The exact implementation can change over time. When this map becomes outdated, <strong>update this page</strong>.</p><hr><h1>4. What Each Layer Does</h1><h2>Public API</h2><p>The public API is what downstream clients should normally use.</p><p>Examples:</p><pre><code class="language-text">Compat
Krynet
Platform
Application
Window

graphics/
network/
storage/
filesystem/
clipboard/
events/
</code></pre><p>Public APIs need the highest compatibility discipline because downstream clients may depend on them.</p><hr><h2>Internal Layer</h2><p>The internal layer handles implementation plumbing.</p><p>Examples:</p><pre><code class="language-text">internal/Backend.java
internal/BackendRegistry.java
internal/PlatformDetector.java
internal/RuntimeState.java
</code></pre><p>Typical responsibilities include:</p><ul><li><p>detecting the current platform</p></li><li><p>selecting a backend</p></li><li><p>maintaining runtime state</p></li><li><p>dispatching public API operations</p></li><li><p>connecting APIs to platform implementations</p></li></ul><p>Downstream clients should generally <strong>not depend directly on internal classes</strong>.</p><hr><h2>Backend Layer</h2><p>The backend layer contains platform-specific implementation.</p><p>Current documented platform families are:</p><pre><code class="language-text">backend/windows/
backend/linux/
backend/macos/
backend/android/
backend/ios/
</code></pre><p>Backend code is where operating-system-specific behavior belongs.</p><hr><h1>5. The Most Important Architecture Rule</h1><p>Keep this direction:</p><pre><code class="language-text">PUBLIC API
    ↓
INTERNAL
    ↓
BACKEND
    ↓
OPERATING SYSTEM
</code></pre><p>Avoid turning it into:</p><pre><code class="language-text">PUBLIC API
    ├── Windows code
    ├── Linux code
    ├── macOS code
    ├── Android code
    └── iOS code
</code></pre><p>unless there is a very good architectural reason.</p><p>For example, if fixing Linux clipboard behavior, normally start here:</p><pre><code class="language-text">clipboard/Clipboard.java
        ↓
internal backend routing
        ↓
backend/linux/
</code></pre><p>Do <strong>not</strong> immediately put Linux-specific code into the common clipboard API.</p><hr><h1>6. Where Do I Make This Change?</h1>
Problem | Start Here
-- | --
Initialization | Compat.java
Shutdown/lifecycle | Compat.java
Runtime options | Krynet.java
Platform information | Platform.java
Application behavior | Application.java
Window API | Window.java
Graphics API | graphics/Graphics.java
Network API | network/Network.java
Storage API | storage/Storage.java
Filesystem API | filesystem/FileSystem.java
Clipboard API | clipboard/Clipboard.java
Events API | events/Events.java
Platform detection | internal/PlatformDetector.java
Backend selection | internal/BackendRegistry.java
Backend interface | internal/Backend.java
Runtime state | internal/RuntimeState.java
Windows behavior | backend/windows/
Linux behavior | backend/linux/
macOS behavior | backend/macos/
Android behavior | backend/android/
iOS behavior | backend/ios/

<h3>Simple rule</h3><p><strong>If the bug only affects one operating system, start in that platform's backend.</strong></p><p><strong>If every platform is affected, inspect the common API and internal layer first.</strong></p><hr><h1>7. Adding a New Feature</h1><p>Before writing code, determine whether the feature is:</p><h3>A. A new cross-platform capability</h3><p>Example:</p><pre><code class="language-text">Clipboard
    └── new operation
</code></pre><p>The public API needs a defined contract.</p><p>Then each supported backend needs an implementation.</p><h3>B. A platform-specific implementation</h3><p>Example:</p><pre><code class="language-text">Linux clipboard implementation is broken
</code></pre><p>Do not change the public API unless the API itself is wrong.</p><p>Fix:</p><pre><code class="language-text">backend/linux/
</code></pre><p>instead.</p><hr><h1>8. Adding a New Public API</h1><p>Use this process:</p><pre><code class="language-text">1. Define the capability.
        ↓
2. Decide whether Compat should expose it.
        ↓
3. Define the platform-neutral API.
        ↓
4. Define success/failure behavior.
        ↓
5. Define initialization requirements.
        ↓
6. Define unsupported-platform behavior.
        ↓
7. Implement each backend.
        ↓
8. Test the implementations.
        ↓
9. Document the API.
        ↓
10. Review compatibility and security impact.
</code></pre><p>Before merging, answer:</p><ul><li><p>What does this method guarantee?</p></li><li><p>Can it fail?</p></li><li><p>How does failure appear?</p></li><li><p>Can it return <code>null</code>?</p></li><li><p>Can it throw?</p></li><li><p>Is it synchronous?</p></li><li><p>Is it thread-safe?</p></li><li><p>Does it require initialization?</p></li><li><p>Is it available on every platform?</p></li><li><p>What happens on unsupported platforms?</p></li></ul><p>Do not leave these decisions for individual backends.</p><hr><h1>9. Unsupported Platform Behavior</h1><p>A cross-platform API needs a defined behavior when the current platform cannot provide the capability.</p><p>Do <strong>not</strong> let different backends independently invent semantics.</p><p>For example, this is bad:</p><pre><code class="language-text">Windows → null
Linux   → exception
Android → empty string
iOS     → silently ignored
</code></pre><p>unless that difference is explicitly part of the API contract.</p><p>Instead, define one documented behavior and make the backends follow it.</p><p>Possible approaches include:</p><pre><code class="language-text">return null
throw UnsupportedOperationException
return a documented error/result
</code></pre><p>The correct choice depends on the API.</p><p>The important part is <strong>consistency and documentation</strong>.</p><hr><h1>10. Backend Development</h1><p>When implementing a backend:</p><pre><code class="language-text">Public API
    ↓
Understand the contract
    ↓
Implement platform behavior
    ↓
Handle platform errors
    ↓
Handle permissions
    ↓
Test actual platform behavior
</code></pre><p>Do not assume that because Java compiles, the platform implementation works.</p><p>A backend is only supported when its actual behavior has been tested.</p><hr><h1>11. Platform Differences</h1><p>Supported platforms do not necessarily provide identical operating-system capabilities.</p><p>Differences can exist in:</p><ul><li><p>filesystem permissions</p></li><li><p>application lifecycle</p></li><li><p>window management</p></li><li><p>graphics</p></li><li><p>clipboard access</p></li><li><p>networking</p></li><li><p>storage</p></li><li><p>security restrictions</p></li><li><p>background execution</p></li><li><p>user permissions</p></li></ul><p>Do not hide meaningful platform differences.</p><p>Document them.</p><p>The compatibility layer should provide a consistent <strong>API</strong>, not pretend that Windows, Linux, macOS, Android, and iOS are the same operating system.</p><hr><h1>12. API Contract Documentation</h1><p>Every public API should eventually document:</p><pre><code class="language-text">Method
    ↓
Purpose
    ↓
Arguments
    ↓
Return value
    ↓
Failure behavior
    ↓
Initialization requirements
    ↓
Thread-safety behavior
    ↓
Platform differences
</code></pre><p>Example:</p><pre><code class="language-text">Clipboard.getText()

Purpose:
    Retrieves text from the current clipboard.

Requires:
    Compat initialization.

Returns:
    Clipboard text according to the documented API contract.

Failure:
    Document the actual failure behavior.

Platform differences:
    Document any platform-specific restrictions.
</code></pre><p>Do not document behavior that the implementation does not actually provide.</p><hr><h1>13. Initialization</h1><p>Compat APIs should be used according to the project's initialization lifecycle.</p><p>Conceptually:</p><pre><code class="language-java">if (!Compat.initialize()) {
    return;
}

// Use Compat APIs.

Compat.shutdown();
</code></pre><p>Do not assume that every API is safe before initialization.</p><p>Likewise, do not introduce initialization dependencies into an API without documenting them.</p><hr><h1>14. Graphics</h1><p>Graphics options are exposed through the Krynet configuration system.</p><p>Documented modes include:</p><pre><code class="language-java">Krynet.GFX_SOFTWARE
Krynet.GFX_HARDWARE
Krynet.GFX_AUTO
</code></pre><p>Example:</p><pre><code class="language-java">Krynet.setOption(
    Krynet.SET_GFX_LAYER,
    Krynet.GFX_AUTO
);
</code></pre><p>The public API expresses the requested graphics behavior.</p><p>The backend determines how that behavior is implemented on the current platform.</p><hr><h1>15. Networking</h1><p>Networking code is security-sensitive.</p><p>When modifying networking:</p><ul><li><p>preserve TLS where required</p></li><li><p>do not disable certificate validation casually</p></li><li><p>do not add plaintext credential handling</p></li><li><p>do not log secrets</p></li><li><p>validate external input</p></li><li><p>document redirects and error behavior</p></li><li><p>consider platform networking restrictions</p></li></ul><p>A compatibility layer should make networking consistent.</p><p>It should not weaken the security model of the client.</p><hr><h1>16. Storage</h1><p>Normal Compat storage should not automatically be treated as secure credential storage.</p><p>Do not put sensitive credentials into ordinary storage unless the API explicitly provides the required security guarantees.</p><p>Sensitive data includes:</p><ul><li><p>passwords</p></li><li><p>private keys</p></li><li><p>authentication tokens</p></li><li><p>session secrets</p></li></ul><p>Prefer the appropriate secure storage facility provided by the platform when one is required.</p><hr><h1>17. Filesystem</h1><p>Filesystem changes require additional care.</p><p>Consider:</p><ul><li><p>path traversal</p></li><li><p>permissions</p></li><li><p>symbolic links</p></li><li><p>relative vs absolute paths</p></li><li><p>platform-specific path syntax</p></li><li><p>sandbox restrictions</p></li><li><p>failure behavior</p></li></ul><p>Do not assume:</p><pre><code class="language-text">C:\something
</code></pre><p>and:</p><pre><code class="language-text">/home/user/something
</code></pre><p>have equivalent semantics.</p><p>Filesystem APIs should define their expected path behavior.</p><hr><h1>1</h1></body></html>