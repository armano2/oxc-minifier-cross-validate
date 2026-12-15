# swc / differs — Output differs at equal length

Fixtures: 57

[← swc](README.md) · [← all families](../README.md)

## `swc/collapse-vars/cascade-statement/conditionals`

- tags: `join vars`, `sequences`

```js
function branch(value) {
	if (value) return value;
	else console.log('else');
}
console.log(branch(1));
branch(0);

```

```diff
--- reference
+++ oxc
@@ -2,5 +2,4 @@
 	if (value) return value;
 	console.log('else');
 }
-console.log(branch(1));
-branch(0);
+console.log(branch(1)), branch(0);

```

## `swc/issues/10250`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export function example(value) {
	if (value === undefined) {
		return undefined;
	}
	if (someConditional()) {
		return value;
	}
	return doSomething(value);
}

```

```diff
--- reference
+++ oxc
@@ -1,3 +1,3 @@
 export function example(value) {
-	if (void 0 !== value) return someConditional() ? value : doSomething(value);
+	if (value !== void 0) return someConditional() ? value : doSomething(value);
 }

```

## `swc/issues/10720`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export function someFn({ someVal, shouldBreak }) {
	switch (someVal) {
		case 'one':
			// if there is a certain condition, we exit
			if (shouldBreak === 'break') {
				break;
			}
			return 1;
		default: return 0;
	}
	// this code gets hit if we break
	return 11;
}

```

```diff
--- reference
+++ oxc
@@ -2,7 +2,7 @@
 	switch (someVal) {
 		case 'one':
 			// if there is a certain condition, we exit
-			if ('break' === shouldBreak) break;
+			if (shouldBreak === 'break') break;
 			return 1;
 		default: return 0;
 	}

```

## `swc/issues/10885`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
import { useState } from 'react';
import { getCondition, doSomething } from './utils';
export default function useMeow() {
	const [state, setState] = useState('init');
	const onMeow = async () => {
		switch (state) {
			case 'init': {
				const innerCondition = getCondition();
				switch (innerCondition) {
					case 'a': break;
					case 'b': break;
					default: await doSomething();
				}
				break;
			}
			default: {
				await doSomething();
				break;
			}
		}
	};
	return { onMeow };
}

```

```diff
--- reference
+++ oxc
@@ -3,7 +3,7 @@
 export default function useMeow() {
 	let [state, setState] = useState('init');
 	return { onMeow: async () => {
-		if ('init' === state) switch (getCondition()) {
+		if (state === 'init') switch (getCondition()) {
 			case 'a':
 			case 'b': break;
 			default: await doSomething();

```

## `swc/issues/11034`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export function f() {
	const foo = window.e ? 'bar' : 'baz';
	foo = `it's not allowed`;
	console.log(`foo=${foo}`);
}

```

```diff
--- reference
+++ oxc
@@ -1,5 +1,4 @@
 export function f() {
 	const foo = window.e ? 'bar' : 'baz';
-	foo = 'it\'s not allowed';
-	console.log(`foo=${foo}`);
+	foo = 'it\'s not allowed', console.log(`foo=${foo}`);
 }

```

## `swc/issues/11084`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
// Test case 1: Object property destructuring assignment
const bin = {
	hasMore: false,
	hasDisorder: false
};
[bin.hasMore, bin.hasDisorder] = [true, true];
console.log(bin.hasMore, bin.hasDisorder);
// Test case 2: Array element destructuring assignment
const arr = [1, 2];
[arr[0], arr[1]] = [arr[1], arr[0]];
console.log(arr);
// Test case 3: Nested object destructuring
const obj = {
	a: { x: 0 },
	b: { y: 0 }
};
[obj.a.x, obj.b.y] = [10, 20];
console.log(obj.a.x, obj.b.y);
// Test case 4: Mixed literals and expressions
const state = { flag: false };
[state.flag] = [true];
console.log(state.flag);

```

```diff
--- reference
+++ oxc
@@ -3,20 +3,16 @@
 	hasMore: !1,
 	hasDisorder: !1
 };
-[bin.hasMore, bin.hasDisorder] = [!0, !0];
-console.log(bin.hasMore, bin.hasDisorder);
+[bin.hasMore, bin.hasDisorder] = [!0, !0], console.log(bin.hasMore, bin.hasDisorder);
 // Test case 2: Array element destructuring assignment
 const arr = [1, 2];
-[arr[0], arr[1]] = [arr[1], arr[0]];
-console.log(arr);
+[arr[0], arr[1]] = [arr[1], arr[0]], console.log(arr);
 // Test case 3: Nested object destructuring
 const obj = {
 	a: { x: 0 },
 	b: { y: 0 }
 };
-[obj.a.x, obj.b.y] = [10, 20];
-console.log(obj.a.x, obj.b.y);
+[obj.a.x, obj.b.y] = [10, 20], console.log(obj.a.x, obj.b.y);
 // Test case 4: Mixed literals and expressions
 const state = { flag: !1 };
-[state.flag] = [!0];
-console.log(state.flag);
+[state.flag] = [!0], console.log(state.flag);

```

## `swc/issues/11645/eval-parent-scope-nested-block`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `1 iteration`

```js
function outer() {
	let f = (a) => a;
	eval('f = (_, b) => b');
	{
		return f(1, 2);
	}
}
console.log(outer());

```

```diff
--- reference
+++ oxc
@@ -1,6 +1,5 @@
 function outer() {
 	let f = (a) => a;
-	eval('f = (_, b) => b');
-	return f(1, 2);
+	return eval('f = (_, b) => b'), f(1, 2);
 }
 console.log(outer());

```

## `swc/issues/11645/eval-rebind-scope`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `1 iteration`

```js
function outer() {
	let f = (a) => a;
	eval('f = (_, b) => b');
	return f(1, 2);
}
console.log(outer());

```

```diff
--- reference
+++ oxc
@@ -1,6 +1,5 @@
 function outer() {
 	let f = (a) => a;
-	eval('f = (_, b) => b');
-	return f(1, 2);
+	return eval('f = (_, b) => b'), f(1, 2);
 }
 console.log(outer());

```

## `swc/issues/11645/unresolved-global-rebind`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `1 iteration`

```js
f = (a) => a;
globalThis.f = (_, b) => b;
console.log(f(1, 2));

```

```diff
--- reference
+++ oxc
@@ -1,3 +1 @@
-f = (a) => a;
-globalThis.f = (_, b) => b;
-console.log(f(1, 2));
+f = (a) => a, globalThis.f = (_, b) => b, console.log(f(1, 2));

```

## `swc/issues/11684/identifier-aliases`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
function FunctionTarget(value) {
	this.value = value;
}
var FunctionAlias = FunctionTarget;
out.FunctionAlias = FunctionAlias;
out.functionAlias = new FunctionAlias(1, 2, 3);
class ClassTarget {
	constructor(value) {
		this.value = value;
	}
}
var ClassAlias = ClassTarget;
out.ClassAlias = ClassAlias;
out.classAlias = new ClassAlias(1, 2, 3);
var { DestructuredCtor } = constructors;
out.DestructuredCtor = DestructuredCtor;
out.destructured = new DestructuredCtor(1, 2, 3);

```

```diff
--- reference
+++ oxc
@@ -2,16 +2,13 @@
 	this.value = value;
 }
 var FunctionAlias = FunctionTarget;
-out.FunctionAlias = FunctionAlias;
-out.functionAlias = new FunctionAlias(1, 2, 3);
+out.FunctionAlias = FunctionAlias, out.functionAlias = new FunctionAlias(1, 2, 3);
 class ClassTarget {
 	constructor(value) {
 		this.value = value;
 	}
 }
 var ClassAlias = ClassTarget;
-out.ClassAlias = ClassAlias;
-out.classAlias = new ClassAlias(1, 2, 3);
+out.ClassAlias = ClassAlias, out.classAlias = new ClassAlias(1, 2, 3);
 var { DestructuredCtor } = constructors;
-out.DestructuredCtor = DestructuredCtor;
-out.destructured = new DestructuredCtor(1, 2, 3);
+out.DestructuredCtor = DestructuredCtor, out.destructured = new DestructuredCtor(1, 2, 3);

```

## `swc/issues/12184/computed-members`


```js
function nested(obj) {
	console.log(obj.a[DEBUG]);
}
function optional(obj) {
	console.log(obj?.[DEBUG]);
}
nested({ a: { false: 'nested' } });
optional({ false: 'optional' });

```

```diff
--- reference
+++ oxc
@@ -1,8 +1,8 @@
 function nested(obj) {
-	console.log(obj.a[false]);
+	console.log(obj.a[DEBUG]);
 }
 function optional(obj) {
-	console.log(obj?.[false]);
+	console.log(obj?.[DEBUG]);
 }
 nested({ a: { false: 'nested' } });
 optional({ false: 'optional' });

```

## `swc/issues/12190`

- tags: `type:cjs`, `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
function deleteLocal() {
	var local = 1;
	return delete local;
}
console.log(deleteLocal());
console.log(delete undefined);
__swc_delete_12190 = 1;
console.log(delete __swc_delete_12190);
console.log(typeof __swc_delete_12190);

```

```diff
--- reference
+++ oxc
@@ -1,4 +1,4 @@
-function deleteLocal() {
-	return !1;
-}
-console.log(deleteLocal()), console.log(!1), __swc_delete_12190 = 1, console.log(delete __swc_delete_12190), console.log(typeof __swc_delete_12190);
+console.log(function() {
+	var local = 1;
+	return delete local;
+}()), console.log(!1), __swc_delete_12190 = 1, console.log(delete __swc_delete_12190), console.log(typeof __swc_delete_12190);

```

## `swc/issues/12218/literal-spread`

- tags: `type:cjs`, `remove unused`

```js
(function(a, b, c) {
	console.log(a, c);
})(...[1, 2], 3);

```

```diff
--- reference
+++ oxc
@@ -1,3 +1,3 @@
 (function(a, b, c) {
 	console.log(a, c);
-})(1, 0, 3);
+})(1, 2, 3);

```

## `swc/issues/12218/no-spread`

- tags: `type:cjs`, `remove unused`

```js
(function(a, b, c) {
	console.log(a, c);
})(1, 2, 3);

```

```diff
--- reference
+++ oxc
@@ -1,3 +1,3 @@
 (function(a, b, c) {
 	console.log(a, c);
-})(1, 0, 3);
+})(1, 2, 3);

```

## `swc/issues/2078/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
let rerenderQueue = [1];
let queue;
while (rerenderQueue.length > 0) {
	queue = rerenderQueue.sort();
	rerenderQueue = [];
	queue.forEach((c) => console.log(c));
}

```

```diff
--- reference
+++ oxc
@@ -1,2 +1,2 @@
-let queue, rerenderQueue = [1];
+let rerenderQueue = [1], queue;
 for (; rerenderQueue.length > 0;) queue = rerenderQueue.sort(), rerenderQueue = [], queue.forEach((c) => console.log(c));

```

## `swc/issues/3173/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export const IndexPage = (value) => {
	if (value === 'loading') {
		return 1;
	} else if (value === 'error') {
		return 2;
	} else {
		return 3;
	}
	return 4;
};

```

```diff
--- reference
+++ oxc
@@ -1 +1 @@
-export const IndexPage = (value) => 'loading' === value ? 1 : 'error' === value ? 2 : 3;
+export const IndexPage = (value) => value === 'loading' ? 1 : value === 'error' ? 2 : 3;

```

## `swc/issues/4845`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
console.log(a + ((b ? 'c' : 'd') + 1));

```

```diff
--- reference
+++ oxc
@@ -1 +1 @@
-console.log(a + (b ? 'c' : 'd') + '1');
+console.log(a + ((b ? 'c' : 'd') + 1));

```

## `swc/issues/6407/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export default class Demo {
	static encode(value) {
		const ranges = [];
		let range = [];
		let retrString = A.encode(value);
		let bitField = '';
		value.forEach((curValue, i) => {
			bitField += B.encode(curValue);
			range.push(i);
			ranges.push(range);
		});
		retrString += '.';
		retrString += C.encode(ranges);
		return retrString;
	}
}
console.log(Deno.encode());

```

```diff
--- reference
+++ oxc
@@ -2,9 +2,7 @@
 	static encode(value) {
 		let ranges = [], range = [], retrString = A.encode(value), bitField = '';
 		return value.forEach((curValue, i) => {
-			bitField += B.encode(curValue);
-			range.push(i);
-			ranges.push(range);
+			bitField += B.encode(curValue), range.push(i), ranges.push(range);
 		}), retrString += '.', retrString += C.encode(ranges);
 	}
 }

```

## `swc/issues/6422/2`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
import assert from 'assert';
let result = 'FAIL';
const unused = { ...{ get prop() {
	result = 'PASS';
} } };
assert.strictEqual(result, 'PASS');

```

```diff
--- reference
+++ oxc
@@ -2,5 +2,4 @@
 let result = 'FAIL';
 ({ ...{ get prop() {
 	result = 'PASS';
-} } });
-assert.strictEqual(result, 'PASS');
+} } }), assert.strictEqual(result, 'PASS');

```

## `swc/issues/7634/1`

- tags: `mangle`, `mangle top level`, `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
import Foo from './foo.js';
export const Bar = Foo;
function someRecursiveFunction(value) {
	return value.map(someRecursiveFunction);
}
export default someRecursiveFunction;

```

```diff
--- reference
+++ oxc
@@ -1,5 +1,6 @@
-import o from './foo.js';
-export const Bar = o;
-export default (function o(r) {
-	return r.map(o);
-});
+import e from './foo.js';
+export const Bar = e;
+function t(e) {
+	return e.map(t);
+}
+export default t;

```

## `swc/issues/7969`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
let a = 0;
function f(arr) {
	let b = a;
	return `${arr.map((child) => {
		a = b + 'str';
	})}`;
}
function g(arr) {
	return f(arr);
}
globalThis.g = g;
g([
	1,
	2,
	3
]);
console.log(a);

```

```diff
--- reference
+++ oxc
@@ -8,10 +8,8 @@
 function g(arr) {
 	return f(arr);
 }
-globalThis.g = g;
-g([
+globalThis.g = g, g([
 	1,
 	2,
 	3
-]);
-console.log(a);
+]), console.log(a);

```

## `swc/issues/7984`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
getInitialProps = (code) => {
	let statusCode, message;
	if (code) {
		statusCode = code;
	}
	switch (statusCode) {
		case 404:
			message = '404';
			break;
		default: message = '500';
	}
	return {
		statusCode,
		message
	};
};

```

```diff
--- reference
+++ oxc
@@ -1,6 +1,6 @@
 getInitialProps = (code) => {
 	let statusCode, message;
-	return code && (statusCode = code), message = 404 === statusCode ? '404' : '500', {
+	return code && (statusCode = code), message = statusCode === 404 ? '404' : '500', {
 		statusCode,
 		message
 	};

```

## `swc/issues/8161`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
function run(flag, output = 'a output') {
	if (flag === 'b') {
		output = 'b output';
	}
	console.log(output);
}
run('a');
run('b');

```

```diff
--- reference
+++ oxc
@@ -1,4 +1,4 @@
 function run(flag, output = 'a output') {
-	'b' === flag && (output = 'b output'), console.log(output);
+	flag === 'b' && (output = 'b output'), console.log(output);
 }
 run('a'), run('b');

```

## `swc/issues/9186/2`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
console.log((function() {
	while (true) {
		console.log(123);
	}
})());
console.log((function(a = this.a) {
	while (true) {
		console.log(123);
	}
})());

```

```diff
--- reference
+++ oxc
@@ -1,6 +1,5 @@
-console.log((() => {
-	while (true) console.log(123);
+console.log((function() {
+	for (;;) console.log(123);
+})()), console.log((function(a = this.a) {
+	for (;;) console.log(123);
 })());
-console.log(function(a = this.a) {
-	while (true) console.log(123);
-}());

```

## `swc/issues/9650`

- tags: `mangle`, `keep function names`, `keep class names`, `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export function logVariables(var1, var2, var3, var4, var5, var6, var7, var8, var9, var10, var11, var12, var13, var14, var15, var16, var17, var18, var19, var20, var21, var22, var23, var24, var25, var26, var27, var28, var29, var30, var101, var201, var301, var401, var501, var601, var701, var801, var901, var1001, var1101, var1201, var1301, var1401, var1501, var1601, var1701, var1801, var1901, var2001, var2101, var2201, var2301, var2401, var2501, var2601, var2701, var2801, var2901, var3001) {
	console.log(var1, var2, var3, var4, var5, var6, var7, var8, var9, var10, var11, var12, var13, var14, var15, var16, var17, var18, var19, var20, var21, var22, var23, var24, var25, var26, var27, var28, var29, var30);
}

```

```diff
--- reference
+++ oxc
@@ -1,3 +1,3 @@
-export function logVariables(o, l, e, n, a, c, g, i, r, s, t, b, f, p, u, x, V, d, h, j, k, m, q, v, w, y, z, A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, U, W, X, Y, Z, _, oo, ol, oe, on, oa, oc, og) {
-	console.log(o, l, e, n, a, c, g, i, r, s, t, b, f, p, u, x, V, d, h, j, k, m, q, v, w, y, z, A, B, C);
+export function logVariables(e, t, n, r, i, a, o, s, c, l, u, d, f, p, m, h, g, _, v, y, b, x, S, C, w, T, E, D, O, k, A, j, M, N, P, F, I, L, R, z, B, V, H, U, W, G, K, q, J, Y, X, Z, Q, ee, te, ne, re, ie, ae, oe) {
+	console.log(e, t, n, r, i, a, o, s, c, l, u, d, f, p, m, h, g, _, v, y, b, x, S, C, w, T, E, D, O, k);
 }

```

## `swc/issues/framer-motion/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
// `resolveVariantFromProps` in framer-motion
// https://github.com/motiondivision/motion/blob/ecd97f7dce8954be300aa73ab6a96208437941c5/packages/framer-motion/src/render/utils/resolve-variants.ts#L31-L72
export function resolveVariantFromProps(props, definition, custom, visualElement) {
	if (typeof definition === 'function') {
		const [current, velocity] = getValueState(visualElement);
		definition = definition(custom !== undefined ? custom : props.custom, current, velocity);
	}
	if (typeof definition === 'string') {
		definition = props.variants && props.variants[definition];
	}
	if (typeof definition === 'function') {
		const [current, velocity] = getValueState(visualElement);
		definition = definition(custom !== undefined ? custom : props.custom, current, velocity);
	}
	return definition;
}

```

```diff
--- reference
+++ oxc
@@ -1,13 +1,13 @@
 // `resolveVariantFromProps` in framer-motion
 // https://github.com/motiondivision/motion/blob/ecd97f7dce8954be300aa73ab6a96208437941c5/packages/framer-motion/src/render/utils/resolve-variants.ts#L31-L72
 export function resolveVariantFromProps(props, definition, custom, visualElement) {
-	if ('function' == typeof definition) {
+	if (typeof definition == 'function') {
 		let [current, velocity] = getValueState(visualElement);
-		definition = definition(void 0 !== custom ? custom : props.custom, current, velocity);
+		definition = definition(custom === void 0 ? props.custom : custom, current, velocity);
 	}
-	if ('string' == typeof definition && (definition = props.variants && props.variants[definition]), 'function' == typeof definition) {
+	if (typeof definition == 'string' && (definition = props.variants && props.variants[definition]), typeof definition == 'function') {
 		let [current, velocity] = getValueState(visualElement);
-		definition = definition(void 0 !== custom ? custom : props.custom, current, velocity);
+		definition = definition(custom === void 0 ? props.custom : custom, current, velocity);
 	}
 	return definition;
 }

```

## `swc/issues/non-finite-conditional-arithmetic`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `2 iterations`

```js
function classify(value) {
	if (Number.isNaN(value)) {
		return 'NaN';
	}
	if (Object.is(value, -0)) {
		return '-0';
	}
	return String(value);
}
function test(flag) {
	console.log([
		flag ? Infinity : 0,
		flag ? 0 : Infinity,
		flag ? 1 : -0,
		flag ? -0 : 1
	].map(classify).join(','));
}
globalThis.trueValue = true;
globalThis.falseValue = false;
test(globalThis.trueValue);
test(globalThis.falseValue);

```

```diff
--- reference
+++ oxc
@@ -3,8 +3,8 @@
 }
 function test(flag) {
 	console.log([
-		flag ? 1 / 0 : 0,
-		flag ? 0 : 1 / 0,
+		flag ? 1e400 : 0,
+		flag ? 0 : 1e400,
 		flag ? 1 : -0,
 		flag ? -0 : 1
 	].map(classify).join(','));

```

## `swc/issues/react/hooks/5`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
const CONST_1 = 'const1';
const CONST_2 = 'const2';
function useHook1() {
	const [v1, v1_set] = useState(undefined);
	useEffect(() => {
		if (GLOBALS.get(CONST_1) && GLOBALS.get(CONST_2)) {
			v1_set(true);
		} else {
			v1_set(false);
		}
	}, []);
	return v1;
}
function useHook2() {
	const [a1, a1_set] = useState({});
	useEffect(() => {
		a1_set(JSON.parse(GLOBALS.get(CONST1) || '{}'));
	}, []);
	return a1;
}
export function HeaderCTA() {
	const varB = useHook2();
	const varA = useHook1();
	// Loading...
	if (varA === undefined) {
		return null;
	}
	if (varA) {
		return use(varB.field);
	}
	return pure();
}

```

```diff
--- reference
+++ oxc
@@ -10,5 +10,5 @@
 			GLOBALS.get('const1') && GLOBALS.get('const2') ? v1_set(!0) : v1_set(!1);
 		}, []), v1;
 	}();
-	return void 0 === varA ? null : varA ? use(varB.field) : pure();
+	return varA === void 0 ? null : varA ? use(varB.field) : pure();
 }

```

## `swc/next/30498/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export function string_create() {
	return new StringSchema();
}
export class StringSchema extends BaseSchema {
	matches(regex, options) {
		let excludeEmptyString = false;
		let message;
		let name;
		if (options) {
			if (typeof options === 'object') {
				({excludeEmptyString = false, message, name} = options);
			} else {
				message = options;
			}
		}
		return this.test({
			name: name || 'matches',
			message: message || string.matches,
			params: { regex },
			test: (value) => isAbsent(value) || value === '' && excludeEmptyString || value.search(regex) !== -1
		});
	}
}
string_create.prototype = StringSchema.prototype;

```

```diff
--- reference
+++ oxc
@@ -3,12 +3,12 @@
 }
 export class StringSchema extends BaseSchema {
 	matches(regex, options) {
-		let message, name, excludeEmptyString = !1;
-		return options && ('object' == typeof options ? {excludeEmptyString = !1, message, name} = options : message = options), this.test({
+		let excludeEmptyString = !1, message, name;
+		return options && (typeof options == 'object' ? {excludeEmptyString = !1, message, name} = options : message = options), this.test({
 			name: name || 'matches',
 			message: message || string.matches,
 			params: { regex },
-			test: (value) => isAbsent(value) || '' === value && excludeEmptyString || -1 !== value.search(regex)
+			test: (value) => isAbsent(value) || value === '' && excludeEmptyString || value.search(regex) !== -1
 		});
 	}
 }

```

## `swc/projects/angular/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
function isUndefined(value) {
	return 'undefined' == typeof value;
}
function isDefined(value) {
	return 'undefined' != typeof value;
}

```

```diff
--- reference
+++ oxc
@@ -1,6 +1,6 @@
 function isUndefined(value) {
-	return void 0 === value;
+	return value === void 0;
 }
 function isDefined(value) {
-	return void 0 !== value;
+	return value !== void 0;
 }

```

## `swc/projects/backbone/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
var _ = root._;
if (!_ && typeof require !== 'undefined') _ = require('underscore');

```

```diff
--- reference
+++ oxc
@@ -1,2 +1,2 @@
 var _ = root._;
-!_ && 'u' > typeof require && (_ = require('underscore'));
+!_ && typeof require < 'u' && (_ = require('underscore'));

```

## `swc/projects/backbone/11`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export const obj = { navigate: function(fragment, options) {
	if (!History.started) return false;
	if (!options || options === true) options = { trigger: !!options };
} };

```

```diff
--- reference
+++ oxc
@@ -1,4 +1,4 @@
 export const obj = { navigate: function(fragment, options) {
 	if (!History.started) return !1;
-	options && !0 !== options || (options = { trigger: !!options });
+	options && options !== !0 || (options = { trigger: !!options });
 } };

```

## `swc/projects/jquery/10`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export const obj = { when: function(subordinate) {
	var i = 0, resolveValues = core_slice.call(arguments), length = resolveValues.length, remaining = length !== 1 || subordinate && jQuery.isFunction(subordinate.promise) ? length : 0, deferred = remaining === 1 ? subordinate : jQuery.Deferred(), updateFunc = function(i, contexts, values) {
		return function(value) {
			contexts[i] = this;
			values[i] = arguments.length > 1 ? core_slice.call(arguments) : value;
			if (values === progressValues) {
				deferred.notifyWith(contexts, values);
			} else if (!--remaining) {
				deferred.resolveWith(contexts, values);
			}
		};
	}, progressValues, progressContexts, resolveContexts;
	// add listeners to Deferred subordinates; treat others as resolved
	if (length > 1) {
		progressValues = new Array(length);
		progressContexts = new Array(length);
		resolveContexts = new Array(length);
		for (; i < length; i++) {
			if (resolveValues[i] && jQuery.isFunction(resolveValues[i].promise)) {
				resolveValues[i].promise().done(updateFunc(i, resolveContexts, resolveValues)).fail(deferred.reject).progress(updateFunc(i, progressContexts, progressValues));
			} else {
				--remaining;
			}
		}
	}
	// if we're not waiting on anything, resolve the master
	if (!remaining) {
		deferred.resolveWith(resolveContexts, resolveValues);
	}
	return deferred.promise();
} };

```

```diff
--- reference
+++ oxc
@@ -1,9 +1,9 @@
 export const obj = { when: function(subordinate) {
-	var progressValues, progressContexts, resolveContexts, i = 0, resolveValues = core_slice.call(arguments), length = resolveValues.length, remaining = 1 !== length || subordinate && jQuery.isFunction(subordinate.promise) ? length : 0, deferred = 1 === remaining ? subordinate : jQuery.Deferred(), updateFunc = function(i, contexts, values) {
+	var i = 0, resolveValues = core_slice.call(arguments), length = resolveValues.length, remaining = length !== 1 || subordinate && jQuery.isFunction(subordinate.promise) ? length : 0, deferred = remaining === 1 ? subordinate : jQuery.Deferred(), updateFunc = function(i, contexts, values) {
 		return function(value) {
 			contexts[i] = this, values[i] = arguments.length > 1 ? core_slice.call(arguments) : value, values === progressValues ? deferred.notifyWith(contexts, values) : --remaining || deferred.resolveWith(contexts, values);
 		};
-	};
+	}, progressValues, progressContexts, resolveContexts;
 	// add listeners to Deferred subordinates; treat others as resolved
 	if (length > 1) for (progressValues = Array(length), progressContexts = Array(length), resolveContexts = Array(length); i < length; i++) resolveValues[i] && jQuery.isFunction(resolveValues[i].promise) ? resolveValues[i].promise().done(updateFunc(i, resolveContexts, resolveValues)).fail(deferred.reject).progress(updateFunc(i, progressContexts, progressValues)) : --remaining;
 	return remaining || deferred.resolveWith(resolveContexts, resolveValues), deferred.promise();

```

## `swc/projects/jquery/22`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export const obj = { set: function(elem, value, extra) {
	var styles = extra && getStyles(elem);
	return setPositiveNumber(elem, value, extra ? augmentWidthOrHeight(elem, name, extra, jQuery.support.boxSizing && jQuery.css(elem, 'boxSizing', false, styles) === 'border-box', styles) : 0);
} };

```

```diff
--- reference
+++ oxc
@@ -1,4 +1,4 @@
 export const obj = { set: function(elem, value, extra) {
 	var styles = extra && getStyles(elem);
-	return setPositiveNumber(elem, value, extra ? augmentWidthOrHeight(elem, name, extra, jQuery.support.boxSizing && 'border-box' === jQuery.css(elem, 'boxSizing', !1, styles), styles) : 0);
+	return setPositiveNumber(elem, value, extra ? augmentWidthOrHeight(elem, name, extra, jQuery.support.boxSizing && jQuery.css(elem, 'boxSizing', !1, styles) === 'border-box', styles) : 0);
 } };

```

## `swc/projects/jquery/5`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export const obj = { each: function(obj, callback, args) {
	var value, i = 0, length = obj.length, isArray = isArraylike(obj);
	if (args) {
		if (isArray) {
			for (; i < length; i++) {
				value = callback.apply(obj[i], args);
				if (value === false) {
					break;
				}
			}
		} else {
			for (i in obj) {
				value = callback.apply(obj[i], args);
				if (value === false) {
					break;
				}
			}
		}
	} else {
		if (isArray) {
			for (; i < length; i++) {
				value = callback.call(obj[i], i, obj[i]);
				if (value === false) {
					break;
				}
			}
		} else {
			for (i in obj) {
				value = callback.call(obj[i], i, obj[i]);
				if (value === false) {
					break;
				}
			}
		}
	}
	return obj;
} };

```

```diff
--- reference
+++ oxc
@@ -1,9 +1,9 @@
 export const obj = { each: function(obj, callback, args) {
 	var i = 0, length = obj.length, isArray = isArraylike(obj);
 	if (args) {
-		if (isArray) for (; i < length && !1 !== callback.apply(obj[i], args); i++);
-		else for (i in obj) if (!1 === callback.apply(obj[i], args)) break;
-	} else if (isArray) for (; i < length && !1 !== callback.call(obj[i], i, obj[i]); i++);
-	else for (i in obj) if (!1 === callback.call(obj[i], i, obj[i])) break;
+		if (isArray) for (; i < length && callback.apply(obj[i], args) !== !1; i++);
+		else for (i in obj) if (callback.apply(obj[i], args) === !1) break;
+	} else if (isArray) for (; i < length && callback.call(obj[i], i, obj[i]) !== !1; i++);
+	else for (i in obj) if (callback.call(obj[i], i, obj[i]) === !1) break;
 	return obj;
 } };

```

## `swc/projects/jquery/8`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
for (; list && firingIndex < firingLength; firingIndex++) {
	if (list[firingIndex].apply(data[0], data[1]) === false && options.stopOnFalse) {
		memory = false;
		break;
	}
}

```

```diff
--- reference
+++ oxc
@@ -1,4 +1,4 @@
-for (; list && firingIndex < firingLength; firingIndex++) if (!1 === list[firingIndex].apply(data[0], data[1]) && options.stopOnFalse) {
+for (; list && firingIndex < firingLength; firingIndex++) if (list[firingIndex].apply(data[0], data[1]) === !1 && options.stopOnFalse) {
 	memory = !1;
 	break;
 }

```

## `swc/projects/mootools/3`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
function foo() {
	this.$chk = function(obj) {
		return !!(obj || obj === 0);
	};
}

```

```diff
--- reference
+++ oxc
@@ -1,5 +1,5 @@
 function foo() {
 	this.$chk = function(obj) {
-		return !!(obj || 0 === obj);
+		return !!(obj || obj === 0);
 	};
 }

```

## `swc/projects/mootools/4`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export const obj = { flatten: function() {
	var array = [];
	for (var i = 0, l = this.length; i < l; i++) {
		var type = typeOf(this[i]);
		if (type == 'null') continue;
		array = array.concat(type == 'array' || type == 'collection' || type == 'arguments' || instanceOf(this[i], Array) ? Array.flatten(this[i]) : this[i]);
	}
	return array;
} };

```

```diff
--- reference
+++ oxc
@@ -1,7 +1,7 @@
 export const obj = { flatten: function() {
 	for (var array = [], i = 0, l = this.length; i < l; i++) {
 		var type = typeOf(this[i]);
-		'null' != type && (array = array.concat('array' == type || 'collection' == type || 'arguments' == type || instanceOf(this[i], Array) ? Array.flatten(this[i]) : this[i]));
+		type != 'null' && (array = array.concat(type == 'array' || type == 'collection' || type == 'arguments' || instanceOf(this[i], Array) ? Array.flatten(this[i]) : this[i]));
 	}
 	return array;
 } };

```

## `swc/projects/react/15`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
function validateFragmentProps(fragment) {
	{
		var keys = Object.keys(fragment.props);
		for (var i = 0; i < keys.length; i++) {
			var key = keys[i];
			if (key !== 'children' && key !== 'key') {
				setCurrentlyValidatingElement$1(fragment);
				error('Invalid prop `%s` supplied to `React.Fragment`. ' + 'React.Fragment can only have `key` and `children` props.', key);
				setCurrentlyValidatingElement$1(null);
				break;
			}
		}
		if (fragment.ref !== null) {
			setCurrentlyValidatingElement$1(fragment);
			error('Invalid attribute `ref` supplied to `React.Fragment`.');
			setCurrentlyValidatingElement$1(null);
		}
	}
}

```

```diff
--- reference
+++ oxc
@@ -1,10 +1,10 @@
 function validateFragmentProps(fragment) {
 	for (var keys = Object.keys(fragment.props), i = 0; i < keys.length; i++) {
 		var key = keys[i];
-		if ('children' !== key && 'key' !== key) {
+		if (key !== 'children' && key !== 'key') {
 			setCurrentlyValidatingElement$1(fragment), error('Invalid prop `%s` supplied to `React.Fragment`. React.Fragment can only have `key` and `children` props.', key), setCurrentlyValidatingElement$1(null);
 			break;
 		}
 	}
-	null !== fragment.ref && (setCurrentlyValidatingElement$1(fragment), error('Invalid attribute `ref` supplied to `React.Fragment`.'), setCurrentlyValidatingElement$1(null));
+	fragment.ref !== null && (setCurrentlyValidatingElement$1(fragment), error('Invalid attribute `ref` supplied to `React.Fragment`.'), setCurrentlyValidatingElement$1(null));
 }

```

## `swc/projects/underscore/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
_.contains = _.include = function(obj, target) {
	if (obj == null) return false;
	if (nativeIndexOf && obj.indexOf === nativeIndexOf) return obj.indexOf(target) != -1;
	return any(obj, function(value) {
		return value === target;
	});
};

```

```diff
--- reference
+++ oxc
@@ -1,5 +1,5 @@
 _.contains = _.include = function(obj, target) {
-	return null != obj && (nativeIndexOf && obj.indexOf === nativeIndexOf ? -1 != obj.indexOf(target) : any(obj, function(value) {
+	return obj == null ? !1 : nativeIndexOf && obj.indexOf === nativeIndexOf ? obj.indexOf(target) != -1 : any(obj, function(value) {
 		return value === target;
-	}));
+	});
 };

```

## `swc/projects/underscore/13`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
_.result = function(object, property) {
	if (object == null) return void 0;
	var value = object[property];
	return _.isFunction(value) ? value.call(object) : value;
};

```

```diff
--- reference
+++ oxc
@@ -1,5 +1,5 @@
 _.result = function(object, property) {
-	if (null != object) {
+	if (object != null) {
 		var value = object[property];
 		return _.isFunction(value) ? value.call(object) : value;
 	}

```

## `swc/projects/underscore/20`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
if ((name == 'shift' || name == 'splice') && obj.length === 0) delete obj[0];

```

```diff
--- reference
+++ oxc
@@ -1 +1 @@
-('shift' == name || 'splice' == name) && 0 === obj.length && delete obj[0];
+(name == 'shift' || name == 'splice') && obj.length === 0 && delete obj[0];

```

## `swc/projects/underscore/23`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
_.once = function(func) {
	var ran = false, memo;
	return function() {
		if (ran) return memo;
		ran = true;
		memo = func.apply(this, arguments);
		func = null;
		return memo;
	};
};

```

```diff
--- reference
+++ oxc
@@ -1,5 +1,5 @@
 _.once = function(func) {
-	var memo, ran = !1;
+	var ran = !1, memo;
 	return function() {
 		return ran || (ran = !0, memo = func.apply(this, arguments), func = null), memo;
 	};

```

## `swc/projects/underscore/9`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
_.once = function(func) {
	var ran = false, memo;
	return function() {
		if (ran) return memo;
		ran = true;
		memo = func.apply(this, arguments);
		func = null;
		return memo;
	};
};

```

```diff
--- reference
+++ oxc
@@ -1,5 +1,5 @@
 _.once = function(func) {
-	var memo, ran = !1;
+	var ran = !1, memo;
 	return function() {
 		return ran || (ran = !0, memo = func.apply(this, arguments), func = null), memo;
 	};

```

## `swc/projects/yui/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
export const E = { test: function(Y) {
	var DOCUMENT = Y.config.doc, useSVG = !Y.config.defaultGraphicEngine || Y.config.defaultGraphicEngine != 'canvas', canvas = DOCUMENT && DOCUMENT.createElement('canvas'), svg = DOCUMENT && DOCUMENT.implementation.hasFeature('http://www.w3.org/TR/SVG11/feature#BasicStructure', '1.1');
	return svg && (useSVG || !canvas);
} };

```

```diff
--- reference
+++ oxc
@@ -1,4 +1,4 @@
 export const E = { test: function(Y) {
-	var DOCUMENT = Y.config.doc, useSVG = !Y.config.defaultGraphicEngine || 'canvas' != Y.config.defaultGraphicEngine, canvas = DOCUMENT && DOCUMENT.createElement('canvas');
+	var DOCUMENT = Y.config.doc, useSVG = !Y.config.defaultGraphicEngine || Y.config.defaultGraphicEngine != 'canvas', canvas = DOCUMENT && DOCUMENT.createElement('canvas');
 	return DOCUMENT && DOCUMENT.implementation.hasFeature('http://www.w3.org/TR/SVG11/feature#BasicStructure', '1.1') && (useSVG || !canvas);
 } };

```

## `swc/projects/yui/3`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
Y.Loader.prototype._rollup = function() {
	var i, j, m, s, r = this.required, roll, info = this.moduleInfo, rolled, c, smod;
	// find and cache rollup modules
	if (this.dirty || !this.rollups) {
		this.rollups = {};
		for (i in info) {
			if (info.hasOwnProperty(i)) {
				m = this.getModule(i);
				// if (m && m.rollup && m.supersedes) {
				if (m && m.rollup) {
					this.rollups[i] = m;
				}
			}
		}
	}
	// make as many passes as needed to pick up rollup rollups
	for (;;) {
		rolled = false;
		// go through the rollup candidates
		for (i in this.rollups) {
			if (this.rollups.hasOwnProperty(i)) {
				// there can be only one, unless forced
				if (!r[i] && (!this.loaded[i] || this.forceMap[i])) {
					m = this.getModule(i);
					s = m.supersedes || [];
					roll = false;
					// @TODO remove continue
					if (!m.rollup) {
						continue;
					}
					c = 0;
					// check the threshold
					for (j = 0; j < s.length; j++) {
						smod = info[s[j]];
						// if the superseded module is loaded, we can't
						// load the rollup unless it has been forced.
						if (this.loaded[s[j]] && !this.forceMap[s[j]]) {
							roll = false;
							break;
						} else if (r[s[j]] && m.type === smod.type) {
							c++;
							roll = c >= m.rollup;
							if (roll) {
								break;
							}
						}
					}
					if (roll) {
						// add the rollup
						r[i] = true;
						rolled = true;
						// expand the rollup's dependencies
						this.getRequires(m);
					}
				}
			}
		}
		// if we made it here w/o rolling up something, we are done
		if (!rolled) {
			break;
		}
	}
};

```

```diff
--- reference
+++ oxc
@@ -1,5 +1,5 @@
 Y.Loader.prototype._rollup = function() {
-	var i, j, m, s, roll, rolled, c, smod, r = this.required, info = this.moduleInfo;
+	var i, j, m, s, r = this.required, roll, info = this.moduleInfo, rolled, c, smod;
 	// find and cache rollup modules
 	if (this.dirty || !this.rollups) for (i in this.rollups = {}, info) info.hasOwnProperty(i) && (m = this.getModule(i)) && m.rollup && (this.rollups[i] = m);
 	// make as many passes as needed to pick up rollup rollups
@@ -7,16 +7,16 @@
 		// go through the rollup candidates
 		for (i in rolled = !1, this.rollups) if (this.rollups.hasOwnProperty(i) && !r[i] && (!this.loaded[i] || this.forceMap[i])) {
 			// @TODO remove continue
-			if (s = (m = this.getModule(i)).supersedes || [], roll = !1, !m.rollup) continue;
+			if (m = this.getModule(i), s = m.supersedes || [], roll = !1, !m.rollup) continue;
 			// check the threshold
-			for (j = 0, c = 0; j < s.length; j++) {
+			for (j = c = 0; j < s.length; j++) {
 				// if the superseded module is loaded, we can't
 				// load the rollup unless it has been forced.
 				if (smod = info[s[j]], this.loaded[s[j]] && !this.forceMap[s[j]]) {
 					roll = !1;
 					break;
 				}
-				if (r[s[j]] && m.type === smod.type && (roll = ++c >= m.rollup)) break;
+				if (r[s[j]] && m.type === smod.type && (c++, roll = c >= m.rollup)) break;
 			}
 			roll && (r[i] = !0, rolled = !0, this.getRequires(m));
 		}

```

## `swc/simple/disable-char-freq/1`

- tags: `mangle`, `mangle top level`, `keep function names`, `keep class names`, `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
var foo;
var bar = 2;
var baz;

```

```diff
--- reference
+++ oxc
@@ -1 +1 @@
-var a, b, c = 2;
+var e, t = 2, n;

```

## `swc/simple/order/fn/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`

```js
function foo() {}
console.log('foo');
function bar() {}

```

```diff
--- reference
+++ oxc
@@ -1,3 +1,3 @@
 function foo() {}
+console.log('foo');
 function bar() {}
-console.log('foo');

```

## `swc/terser/issue-2435-1/1`

- tags: `sequences`, `2 iterations`

```js
if (true || x()) y();
if (true && x()) y();

```

```diff
--- reference
+++ oxc
@@ -1,2 +1 @@
-y();
-x() && y();
+y(), x() && y();

```

## `swc/terser/issue-2435-1/2`

- tags: `sequences`, `2 iterations`

```js
if (x() || true) y();
if (x() && true) y();

```

```diff
--- reference
+++ oxc
@@ -1,2 +1 @@
-x(), y();
-x() && y();
+x(), y(), x() && y();

```

## `swc/terser/issue-2435-1/4`

- tags: `sequences`, `3 iterations`

```js
if (x() || false) y();
if (x() && false) y();

```

```diff
--- reference
+++ oxc
@@ -1,2 +1 @@
-x() && y();
-x();
+x() && y(), x();

```

## `swc/terser/issue-2535-2/1`

- tags: `sequences`

```js
console.log(x() || true || y());
console.log(y() || true || x());
console.log((x() || true) && y());
console.log((y() || true) && x());

```

```diff
--- reference
+++ oxc
@@ -1,4 +1 @@
-console.log(x() || !0);
-console.log(y() || !0);
-console.log((x(), y()));
-console.log((y(), x()));
+console.log(x() || !0), console.log(y() || !0), console.log((x(), y())), console.log((y(), x()));

```

## `swc/terser/issue-2535-2/2`

- tags: `sequences`

```js
console.log(x() && true || y());
console.log(y() && true || x());
console.log(x() && true && y());
console.log(y() && true && x());

```

```diff
--- reference
+++ oxc
@@ -1,4 +1 @@
-console.log(x() && !0 || y());
-console.log(y() && !0 || x());
-console.log(x() && y());
-console.log(y() && x());
+console.log(x() && !0 || y()), console.log(y() && !0 || x()), console.log(x() && y()), console.log(y() && x());

```

## `swc/terser/issue-2535-2/2-1`

- tags: `sequences`

```js
console.log(x() && true || y());
console.log(y() && true || x());

```

```diff
--- reference
+++ oxc
@@ -1,2 +1 @@
-console.log(x() && !0 || y());
-console.log(y() && !0 || x());
+console.log(x() && !0 || y()), console.log(y() && !0 || x());

```

## `swc/terser/issue-2535-2/3`

- tags: `sequences`

```js
console.log(x() || false || y());
console.log(y() || false || x());
console.log((x() || false) && y());
console.log((y() || false) && x());

```

```diff
--- reference
+++ oxc
@@ -1,4 +1 @@
-console.log(x() || y());
-console.log(y() || x());
-console.log((x() || !1) && y());
-console.log((y() || !1) && x());
+console.log(x() || y()), console.log(y() || x()), console.log((x() || !1) && y()), console.log((y() || !1) && x());

```

## `swc/terser/issue-2535-2/3-1`

- tags: `sequences`

```js
console.log((x() || false) && y());
console.log((y() || false) && x());

```

```diff
--- reference
+++ oxc
@@ -1,2 +1 @@
-console.log((x() || !1) && y());
-console.log((y() || !1) && x());
+console.log((x() || !1) && y()), console.log((y() || !1) && x());

```

## `swc/terser/issue-2535-2/4`

- tags: `sequences`

```js
console.log(x() && false || y());
console.log(y() && false || x());
console.log(x() && false && y());
console.log(y() && false && x());

```

```diff
--- reference
+++ oxc
@@ -1,4 +1 @@
-console.log((x(), y()));
-console.log((y(), x()));
-console.log(x() && !1);
-console.log(y() && !1);
+console.log((x(), y())), console.log((y(), x())), console.log(x() && !1), console.log(y() && !1);

```

