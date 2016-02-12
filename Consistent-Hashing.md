Consistent Hashing

# 概论

Consistent Hashing 最大特点是不但要对key进行Hash计算，同时也要对存储服务器也进行Hash计算。当server数从N 增加到 N+1 时，所需要迁移的数据达到理论最小值 1/N+1。(Idea behind: Make adjacent entries map to the same node)

# 对比传统 Hashing

hash(K) mod N
123123123123 =>
123412341234
增加节点(n->n+1)时，只有 n/n(n+1) = 1/(n+1) 会重复 
所以有 n/(n+1) 的key 需要 relocate

# Consistent Hashing

在一个圆环上，用hash的方法把N 台机器分布在圆环上，对于每一个 hash(key), 所对应的Node就是从hash(key)按圆环顺时针方向走第一个遇到的
Node.

# relicates 或称 虚拟节点

可能出现的一个问题是，圆环上的节点分配并不均匀，因此节点之间的负载也不均匀。这时候需要加入虚拟节点，每个物理节点代表M个虚拟节点。一般物理节点越少，虚拟节点就需要越多。

当不同节点负载能力不同时，也可以给能力强的节点赋予更多虚拟节点。

# 关于 Hash function 本身
需要一个Uniform hash function which maps the key uniformly to the hash space. For example: MD5

# No down time during adding server
Add another L2 cache layer...