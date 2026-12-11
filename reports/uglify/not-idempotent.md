# uglify / not-idempotent — Not idempotent (re-compressing changes the output)

Fixtures: 2

[← uglify](README.md) · [← all families](../README.md)

## `uglify/evaluate/issue_1760_1`


```js
!function(a) {
	try {
		throw 0;
	} catch (NaN) {
		a = +'foo';
	}
	console.log(a);
}();

```

```diff
--- reference
+++ oxc
@@ -1,8 +1,8 @@
-!function(a) {
+(function(a) {
 	try {
 		throw 0;
-	} catch (NaN) {
+	} catch {
 		a = 0 / 0;
 	}
 	console.log(a);
-}();
+})();

```

```diff
--- 1st-pass
+++ 2nd-pass
@@ -2,7 +2,7 @@
 	try {
 		throw 0;
 	} catch {
-		a = 0 / 0;
+		a = NaN;
 	}
 	console.log(a);
 })();

```

## `uglify/evaluate/issue_1760_2`


```js
!function(a) {
	try {
		throw 0;
	} catch (Infinity) {
		a = 0x75bcd15 / 0;
	}
	console.log(a);
}();

```

```diff
--- reference
+++ oxc
@@ -1,8 +1,8 @@
-!function(a) {
+(function(a) {
 	try {
 		throw 0;
-	} catch (Infinity) {
-		a = 1 / 0;
+	} catch {
+		a = 0x75bcd15 / 0;
 	}
 	console.log(a);
-}();
+})();

```

```diff
--- 1st-pass
+++ 2nd-pass
@@ -2,7 +2,7 @@
 	try {
 		throw 0;
 	} catch {
-		a = 0x75bcd15 / 0;
+		a = 1e400;
 	}
 	console.log(a);
 })();

```

