In this tutorial we delve into some of the more advanced aspects of inheritance tree generation including explicit inheritance relationship specification and time-reversed tree building.  We do this by showing how MASTER can be used to simulate trees under the well-known structured coalescent model.

An extension of Kingman's coalescent, the structured coalescent gives the probability density of phylogenetic trees conditional on the number, location and time of the sampled lineage tips.  Trees can be drawn from this probability distribution via a backward-time continuous time Markov process.

We set this up by considering a structured population of surviving lineages, with members of an individual lineage within deme i labeled ![L_i](http://latex.codecogs.com/gif.latex?%5Cinline%20L_i).  The reverse-time Markov process involves a pair of reactions. The first describes a coalescent process between two lineages in the same deme:

![Coalescence](http://latex.codecogs.com/gif.latex?2L_i%20%5Coverset%7B%5Cchi_i%7D%7B%5Clongrightarrow%7DL_i)

The coalescent rate ![chi_i](http://latex.codecogs.com/gif.latex?%5Cinline%20%5Cchi_i) is inversely proportional to the total number of individuals (not lineages) contained in that deme and is assumed here to be constant.  The second reaction describes a backward-time migration event where a lineage in deme i moves to deme j.

![Migration](http://latex.codecogs.com/gif.latex?L_i%20%5Coverset%7Bm_%7Bij%7D%7D%7B%5Clongrightarrow%7D%20L_j)

The backward-time migration rate ![m_ij](http://latex.codecogs.com/gif.latex?%5Cinline%20m_%7Bij%7D) is directly related to the forward-time migration rate between these two demes.

# Input file

The MASTER specification of this model is almost identical from a structural standpoint to that in the [[previous tutorial|tutorial 3]]. We use exactly the same `<run>` element, for instance.  The major differences lie in the specification of the model itself and the way in which the output is generated.

## Model



## End condition

## Output

## Complete input file

```xml
<beast version='2.0' namespace='master.beast:beast.core.parameter'>
    <run spec='InheritanceTrajectory'
         verbosity='2'>
        
        <model spec='InheritanceModel'>
            <populationType spec='PopulationType' typeName='L' id='L' dim="2"/>

            <reactionGroup spec='InheritanceReactionGroup' reactionGroupName='Coalescence'>
	      <reaction spec='InheritanceReaction' rate="1.0">
                2L[0]:1 -> L[0]:1
	      </reaction>
	      <reaction spec='InheritanceReaction' rate="1.0">
                2L[1]:1 -> L[1]:1
	      </reaction>
            </reactionGroup>

            <reactionGroup spec='InheritanceReactionGroup' reactionGroupName='Migration'>
	      <reaction spec='InheritanceReaction' rate="1.0">
                L[0] -> L[1]
	      </reaction>
	      <reaction spec='InheritanceReaction' rate="1.0">
                L[1] -> L[0]
	      </reaction>
            </reactionGroup>

        </model>                

        <initialState spec='InitState'>
	  <lineageSeedMultiple spec='MultipleIndividuals' copies="20" time="0.0">
	    <population spec='Population' type='@L' location="1"/>
	  </lineageSeedMultiple>
	  <lineageSeedMultiple spec='MultipleIndividuals' copies="20" time="0.2">
	    <population spec='Population' type='@L' location="0"/>
	  </lineageSeedMultiple>
        </initialState>
        
        <lineageEndCondition spec='LineageEndCondition' nLineages="1"/>
                
        <output spec='NexusOutput' fileName='StructuredCoalescentTree_out.nexus' reverseTime="true"/>
    </run>
</beast>
```

# Visualization

[[images/StructuredCoalescentTree_out.png]]