# Neetcooked — @tribhuwan-anurag

This is my NeetCode grind repo. Every problem I solve (or brute-force until it passes) ends up here, so future me can look back and wonder who wrote this and why.

If you're a recruiter - these are optimal solutions. Very intentional. Extremely planned.

Progress Tracker
Topic	Solved	Emotional State
Arrays & Hashing	0 / 9	😎 "this is easy" (it was not)
Two Pointers	0 / 5	🤏 pointing at things
Sliding Window	0 / 6	🪟 just vibing
Stack	0 / 7	🥞 pancakes
Binary Search	0 / 7	🔍 off by one. always.
Linked List	0 / 11	🔗 where did my pointer go
Trees	0 / 15	🌳 touching grass (digitally)
Heap / Priority Queue	0 / 7	🏔️ heapify my pain
Backtracking	0 / 9	🔙 I'm so back / I'm so cooked
Tries	0 / 3	🌲 don't ask
Graphs	0 / 13	🕸️ it's giving spiderweb
Dynamic Programming	0 / 32	💀 pray for me

(Update this table as I progress. Or don't. I'm not your mom.)

🗂️ Repo Structure
neetcooked/
├── arrays-and-hashing/
├── two-pointers/
└── README.md   <-- you are here 📍

Each solution file looks like this:

python
# Problem: Two Sum
# Difficulty: Easy (lies)
# Time: O(n)
# Space: O(n)
# Attempts: 3 (don't look at the commit history)

class Solution:
    def twoSum(self, nums, target):
        seen = {}
        for i, n in enumerate(nums):
            if target - n in seen:
                return [seen[target - n], i]
            seen[n] = i
🧠 My Process
Read problem
Panic
Attempt brute force
Get TLE
Cry
Watch the NeetCode video
"Ohhh, that makes sense."
Forget it by next week
Repeat
🛠️ Running the Code
bash
git clone https://github.com/<your-username>/neetcooked.git
cd neetcooked
python path/to/solution.py

Works on my machine. Works on my testcase. No other guarantees.

📝 Rules I Try to Follow
✅ Solve it myself first (for at least 20 minutes)
✅ Write down the time and space complexity
✅ Add comments explaining why it works
❌ Don't copy-paste without understanding
❌ Don't claim "I did it in 5 minutes" if I looked at the solution
🙏 Shoutouts
NeetCode, for the goated explanations
Coffee, my real co-author
Stack Overflow, for emotional support
The "Accepted" screen, a better dopamine hit than anything on social media
🤝 Contributing

Found a better solution? Open a PR. Found a bug? Open an issue. Found a way to make DP less scary? Please email me immediately.

📬 Contact

If you're hiring, hmu. If you're also grinding, let's cry together.

"It's not about the destination, it's about the O(log n) journey."
