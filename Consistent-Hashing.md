Consistent Hashing

# 概论

Consistent Hashing 最大特点是不但要对key进行Hash计算，同时也要对存储服务器也进行Hash计算。

# 对比传统 Hashing
hash(K) mod N
123123123123 =>
123412341234
增加节点(n->n+1)时，只有 n/n(n+1) = 1/(n+1) 会重复 
所以有 n/(n+1) 的key 需要relocate

# Consistent Hashing


# 关于 Hash function 本身
需要一个Uniform hash function which 