# Group-Anagrams
given an array of strings strs[].task is to group all strings that are anagrams of each other.The goal is to return the grouped anagrams as a list of lists, where each sublist contains words that are anagrams of each other.
from collections import defaultdict
def groupAnagrams(strs):
    anagram_map = defaultdict(list)
    for word in strs:
        key = ''.join(sorted(word))
        anagram_map[key].append(word)
    return list(anagram_map.values())
strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
print(groupAnagrams(strs))
