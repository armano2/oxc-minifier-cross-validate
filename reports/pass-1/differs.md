# pass-1 / differs — Output differs at equal length

Fixtures: 3

[← pass-1](README.md) · [← all families](../README.md)

## `pass-1/4`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `1 iteration`

```js
export function Nj(a) {
	a: for (;;) {
		for (; null === a.sibling;) {
			if (null === a.return || Mj(a.return)) return null;
			a = a.return;
		}
		for (a.sibling.return = a.return, a = a.sibling; 5 !== a.tag && 6 !== a.tag && 18 !== a.tag;) {
			if (2 & a.flags) continue a;
			if (null === a.child || 4 === a.tag) continue a;
			a.child.return = a, a = a.child;
		}
		if (!(2 & a.flags)) return a.stateNode;
	}
}

```

```diff
--- reference
+++ oxc
@@ -1,11 +1,11 @@
 export function Nj(a) {
 	a: for (;;) {
-		for (; null === a.sibling;) {
-			if (null === a.return || Mj(a.return)) return null;
+		for (; a.sibling === null;) {
+			if (a.return === null || Mj(a.return)) return null;
 			a = a.return;
 		}
-		for (a.sibling.return = a.return, a = a.sibling; 5 !== a.tag && 6 !== a.tag && 18 !== a.tag;) {
-			if (2 & a.flags || null === a.child || 4 === a.tag) continue a;
+		for (a.sibling.return = a.return, a = a.sibling; a.tag !== 5 && a.tag !== 6 && a.tag !== 18;) {
+			if (2 & a.flags || a.child === null || a.tag === 4) continue a;
 			a.child.return = a, a = a.child;
 		}
 		if (!(2 & a.flags)) return a.stateNode;

```

## `pass-1/5`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `1 iteration`

```js
export function Nj(a) {
	a: for (;;) {
		for (; null === a.sibling;) {
			if (null === a.return || Mj(a.return)) return null;
			a = a.return;
		}
		for (a.sibling.return = a.return, a = a.sibling; 5 !== a.tag && 6 !== a.tag && 18 !== a.tag;) {
			if (2 & a.flags || null === a.child || 4 === a.tag) continue a;
			a.child.return = a, a = a.child;
		}
		if (!(2 & a.flags)) return a.stateNode;
	}
}

```

```diff
--- reference
+++ oxc
@@ -1,11 +1,11 @@
 export function Nj(a) {
 	a: for (;;) {
-		for (; null === a.sibling;) {
-			if (null === a.return || Mj(a.return)) return null;
+		for (; a.sibling === null;) {
+			if (a.return === null || Mj(a.return)) return null;
 			a = a.return;
 		}
-		for (a.sibling.return = a.return, a = a.sibling; 5 !== a.tag && 6 !== a.tag && 18 !== a.tag;) {
-			if (2 & a.flags || null === a.child || 4 === a.tag) continue a;
+		for (a.sibling.return = a.return, a = a.sibling; a.tag !== 5 && a.tag !== 6 && a.tag !== 18;) {
+			if (2 & a.flags || a.child === null || a.tag === 4) continue a;
 			a.child.return = a, a = a.child;
 		}
 		if (!(2 & a.flags)) return a.stateNode;

```

## `pass-1/issues/6407/1`

- tags: `drop debugger`, `join vars`, `sequences`, `remove unused`, `1 iteration`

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

