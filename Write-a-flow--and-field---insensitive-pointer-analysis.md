Remember that we need a graph, a solver and a set of analysis rules to implement a pointer analysis. Let us take a look at a simple flow- and field-insensitive inclusion-based pointer analysis implementation. You can simply write it in just around 100 lines of core code. You may also wish to refer to [Andersen.h](https://github.com/SVF-tools/SVF/blob/master/svf/include/WPA/Andersen.h) and [Andersen.cpp](https://github.com/SVF-tools/SVF/blob/master/svf/lib/WPA/Andersen.cpp)  for more detailed implementations.

1) Build a constraint graph from PAG:

```cpp
PointerAnalysis::initialize(module);
consCG = new ConstraintGraph(pag);
```


2) Write a naive constraint solver (for more complex solvers, e.g., wave propagation, please refer to [AndersenWave.cpp](http://www.cse.unsw.edu.au/~corg/svf/doxygen/_andersen_wave_8cpp_source.html) and [AndersenWaveDiff.cpp](http://www.cse.unsw.edu.au/~corg/svf/doxygen/_andersen_wave_diff_8cpp_source.html)):
```cpp
while (!isWorklistEmpty()) {

    NodeID nodeId = popFromWorklist();

    /// process address PAG Edge
    for (ConstraintNode::const_iterator it = node->outgoingAddrsBegin(), eit =
                node->outgoingAddrsEnd(); it != eit; ++it) {
        processAddr(*it);
    }

    /// process Load/Store PAG Edge
    for (PointsTo::iterator piter = getPts(nodeId).begin(), epiter =
                getPts(nodeId).end(); piter != epiter; ++piter) {
        NodeID ptd = *piter;

        for (ConstraintNode::const_iterator it = node->outgoingLoadsBegin(),
                eit = node->outgoingLoadsEnd(); it != eit; ++it) {
            processLoad(ptd, *it);
        }

        for (ConstraintNode::const_iterator it = node->incomingStoresBegin(),
                eit = node->incomingStoresEnd(); it != eit; ++it) {
            processStore(ptd, *it);
        }
    }

    // process copy
    for (ConstraintNode::const_iterator it = node->directOutEdgeBegin(), eit =
                node->directOutEdgeEnd(); it != eit; ++it) {
            processCopy(nodeId, *it);
    }
}
```

3) Write rules for handling different constraints:
```cpp

/*!
 * Process address edges
 * src --addr --> dst
 * pts(dst) |= {src}
 */
void Andersen::processAddr(const AddrCGEdge* addr) {
    if(addPts(addr->getDstID(),addr->getSrcID()))
        pushIntoWorklist(dst);
}

/*!
 * Process load edges
 *	src --load--> dst,
 *	node \in pts(src) ==>  node--copy-->dst
 */
void Andersen::processLoad(NodeID node, const ConstraintEdge* load) {
    return addCopyEdge(node, load->getDstID());
}

/*!
 * Process store edges
 *	src --store--> dst,
 *	node \in pts(dst) ==>  src--copy-->node
 */
void Andersen::processStore(NodeID node, const ConstraintEdge* store) {
    return addCopyEdge(store->getSrcID(), node);
}

/*!
 * Process copy edges
 *	node --copy--> dst,
 *	union pts(dst) with pts(node)
 */
void Andersen::processCopy(NodeID node, const ConstraintEdge* edge) {
    PointsTo& srcPts = getPts(node);
    bool changed = unionPts(edge->getDstID(),srcPts);
    if (changed)
        pushIntoWorklist(dst);
}

```
