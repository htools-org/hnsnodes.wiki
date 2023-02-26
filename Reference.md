## JS Tests with hsd
To run tests locally, this hsd patch may be needed since we need nodes to gossip non-routable addresses:

```patch
diff --git a/lib/net/pool.js b/lib/net/pool.js
index d12d6f42..eb72bae2 100644
--- a/lib/net/pool.js
+++ b/lib/net/pool.js
@@ -1496,7 +1496,8 @@ class Pool extends EventEmitter {
     this.network.time.add(peer.hostname(), packet.time);
     this.nonces.remove(peer.hostname());
 
-    if (!peer.outbound && packet.remote.isRoutable())
+    // if (!peer.outbound && packet.remote.isRoutable())
+    if (!peer.outbound)
       this.hosts.markLocal(packet.remote);
   }
 
@@ -4497,8 +4498,8 @@ class PoolOptions {
     if (options.publicHost != null) {
       const raw = IP.toBuffer(options.publicHost);
 
-      if (!IP.isRoutable(raw))
-        throw new Error('Invalid public host.');
+      // if (!IP.isRoutable(raw))
+      //   throw new Error('Invalid public host.');
 
       this.publicHost = IP.toString(raw);
     }
```