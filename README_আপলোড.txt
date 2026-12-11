GitHub-এ এই ফোল্ডার কাঠামো ধরে ফাইলগুলো আপলোড করুন (পুরনো ফাইল replace হবে):
  index.html, sw.js          -> রুট ফোল্ডারে
  css/home.css               -> css ফোল্ডারে
  js/extras2.js, js/kb.js, js/bot.js -> js ফোল্ডারে
Google Apps Script বা শিটে কিছু বদলাতে হবে না। agent.html সাইটে থাকতে হবে (বট ভোটার তালিকা সেখান থেকে পড়ে)।
আপলোডের পর ব্রাউজারে একবার রিফ্রেশ দিন (সার্ভিস ওয়ার্কার v9)।


=== ভার্সন ১১ (নতুন) — শুধু এই ফাইলগুলো আপলোড করুন, ফোল্ডার ঠিক রেখে ===
index.html, agent.html, sw.js
css/more.css (নতুন)
js/more.js (নতুন), js/qr.js (নতুন), js/house.js (নতুন), js/admin3.js (নতুন), js/bot.js
apps-script/Code.gs  → Apps Script-এ পুরো কোড বদলে পেস্ট করুন, তারপর:
  ১) authorize ফাংশন একবার চালান (নতুন শিট ও Drive অনুমতির জন্য)
  ২) Deploy → Manage deployments → Edit → New version → Deploy (লিংক আগেরটাই থাকবে)
নতুন ফিচার কাজ করবে Apps Script আপডেটের পর। SMS অংশ এই ভার্সনে নেই।
