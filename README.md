# Next-Level Assignment 1

### 1️⃣ interface এবং type এর মধ্যে পার্থক্য (TypeScript)

TypeScript এ `interface` এবং `type` দুটোই ব্যবহার করা হয় data এর structure define করার জন্য, কিন্তু দুটার কাজ পুরোপুরি একই না।

`interface` সাধারণত object এর shape define করার জন্য ব্যবহার করা হয়। বড় project এ এটা খুব কাজে লাগে কারণ একই interface কে extend করে নতুন interface বানানো যায়। একাধিক জায়গায় একই interface ব্যবহার করা সহজ হয়।

অন্যদিকে `type` বেশি flexible। `type` দিয়ে শুধু object না, union type, intersection type, এমনকি primitive type ও define করা যায়। যেমন `string | number` এই ধরনের union type শুধু `type` দিয়েই সহজে করা যায়।

আরেকটা গুরুত্বপূর্ণ পার্থক্য হলো, একই নামে একাধিক `interface` declare করা যায় (declaration merging), কিন্তু `type` এ সেটা সম্ভব না।

সংক্ষেপে বললে:

- Object structure এর জন্য `interface` বেশি উপযোগী
- Complex type, union বা intersection এর জন্য `type` বেশি ভালো

---

### 2️⃣ any, unknown এবং never এর মধ্যে পার্থক্য

TypeScript এ `any`, `unknown`, আর `never` এই তিনটা type অনেক powerful, কিন্তু ভুলভাবে ব্যবহার করলে সমস্যা হতে পারে।

`any` ব্যবহার করলে TypeScript কোনো type checking করে না। মানে যা খুশি assign করা যায়, যেভাবে খুশি ব্যবহার করা যায়। এতে type safety পুরোপুরি নষ্ট হয়ে যায়, তাই production code এ `any` ব্যবহার করা ভালো না।

`unknown` অনেকটা `any` এর মতো, কিন্তু এটা safer। `unknown` type এর value ব্যবহার করতে হলে আগে type check করতে হয়। এতে ভুল হওয়ার chance কমে যায়।

`never` এমন situation বোঝায় যেখানে কোনো value কখনো return হবে না। যেমন কোনো function যদি সবসময় error throw করে বা infinite loop এ চলে যায়, তখন তার return type হতে পারে `never`।

সহজভাবে বললে:

- `any` → কোনো restriction নাই
- `unknown` → আগে check করতে হবে
- `never` → কোনো value আসবে না
