# pass-1 / smaller — Output shorter than expected (possible over-optimization / bug)

Fixtures: 3

[← pass-1](README.md) · [← all families](../README.md)

## `pass-1/7`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `1 iteration`
- size: oxc 52 vs reference 53 (no whitespaces: -1, formatted: -2)

```js
export function foo(i) {
	var a, b;
	return a = i(), b = a, b.x() + b.y();
}

```

```diff
--- reference
+++ oxc
@@ -1,4 +1,4 @@
 export function foo(i) {
-	var a;
-	return (a = i()).x() + a.y();
+	var a = i();
+	return a.x() + a.y();
 }

```

## `pass-1/joda/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `1 iteration`
- size: oxc 311 vs reference 322 (no whitespaces: -11, formatted: -14)

```js
'use strict';
(self['webpackChunk_N_E'] = self['webpackChunk_N_E'] || []).push([[715], { 
/***/ 3266: 
/***/ (function(__unused_webpack_module, __webpack_exports__, __webpack_require__) {
	/* harmony export */ __webpack_require__.d(__webpack_exports__, { 
	/* harmony export */ 'h': function() {
		return LocalDate;
	} });
	var isInit = false;
	function init() {
		if (isInit) {
			return;
		}
		isInit = true;
	}
	init();
}) }]);

```

```diff
--- reference
+++ oxc
@@ -1,10 +1,10 @@
 'use strict';
 (self.webpackChunk_N_E = self.webpackChunk_N_E || []).push([[715], { 
-/***/ 3266: /***/ function(__unused_webpack_module, __webpack_exports__, __webpack_require__) {
+/***/ 3266: (function(__unused_webpack_module, __webpack_exports__, __webpack_require__) {
 	/* harmony export */ __webpack_require__.d(__webpack_exports__, { 
 	/* harmony export */ h: function() {
 		return LocalDate;
 	} });
 	var isInit = !1;
-	isInit || (isInit = !0);
-} }]);
+	isInit ||= !0;
+}) }]);

```

## `pass-1/issue-6405/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `1 iteration`
- size: oxc 23 vs reference 89 (no whitespaces: -66, formatted: -86)

```js
export const fn = () => {
	let val;
	if (!val) {
		return undefined;
		// works as expected if comment out below line
		throw new Error('first');
	}
	if (val.a?.b !== true) {
		throw new Error('second');
	}
	return val;
};

```

```diff
--- reference
+++ oxc
@@ -1,7 +1 @@
-export const fn = () => {
-	let val;
-	if (val) {
-		if (val.a?.b !== !0) throw Error('second');
-		return val;
-	}
-};
+export const fn = () => {};

```

