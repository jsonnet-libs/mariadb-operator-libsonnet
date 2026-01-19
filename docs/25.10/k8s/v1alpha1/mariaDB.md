---
permalink: /25.10/k8s/v1alpha1/mariaDB/
---

# k8s.v1alpha1.mariaDB

"MariaDB is the Schema for the mariadbs API. It is used to define MariaDB clusters."

## Index

* [`fn new(name)`](#fn-new)
* [`obj metadata`](#obj-metadata)
  * [`fn withAnnotations(annotations)`](#fn-metadatawithannotations)
  * [`fn withAnnotationsMixin(annotations)`](#fn-metadatawithannotationsmixin)
  * [`fn withClusterName(clusterName)`](#fn-metadatawithclustername)
  * [`fn withCreationTimestamp(creationTimestamp)`](#fn-metadatawithcreationtimestamp)
  * [`fn withDeletionGracePeriodSeconds(deletionGracePeriodSeconds)`](#fn-metadatawithdeletiongraceperiodseconds)
  * [`fn withDeletionTimestamp(deletionTimestamp)`](#fn-metadatawithdeletiontimestamp)
  * [`fn withFinalizers(finalizers)`](#fn-metadatawithfinalizers)
  * [`fn withFinalizersMixin(finalizers)`](#fn-metadatawithfinalizersmixin)
  * [`fn withGenerateName(generateName)`](#fn-metadatawithgeneratename)
  * [`fn withGeneration(generation)`](#fn-metadatawithgeneration)
  * [`fn withLabels(labels)`](#fn-metadatawithlabels)
  * [`fn withLabelsMixin(labels)`](#fn-metadatawithlabelsmixin)
  * [`fn withName(name)`](#fn-metadatawithname)
  * [`fn withNamespace(namespace)`](#fn-metadatawithnamespace)
  * [`fn withOwnerReferences(ownerReferences)`](#fn-metadatawithownerreferences)
  * [`fn withOwnerReferencesMixin(ownerReferences)`](#fn-metadatawithownerreferencesmixin)
  * [`fn withResourceVersion(resourceVersion)`](#fn-metadatawithresourceversion)
  * [`fn withSelfLink(selfLink)`](#fn-metadatawithselflink)
  * [`fn withUid(uid)`](#fn-metadatawithuid)
* [`obj spec`](#obj-spec)
  * [`fn withArgs(args)`](#fn-specwithargs)
  * [`fn withArgsMixin(args)`](#fn-specwithargsmixin)
  * [`fn withCommand(command)`](#fn-specwithcommand)
  * [`fn withCommandMixin(command)`](#fn-specwithcommandmixin)
  * [`fn withDatabase(database)`](#fn-specwithdatabase)
  * [`fn withEnv(env)`](#fn-specwithenv)
  * [`fn withEnvFrom(envFrom)`](#fn-specwithenvfrom)
  * [`fn withEnvFromMixin(envFrom)`](#fn-specwithenvfrommixin)
  * [`fn withEnvMixin(env)`](#fn-specwithenvmixin)
  * [`fn withImage(image)`](#fn-specwithimage)
  * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specwithimagepullpolicy)
  * [`fn withImagePullSecrets(imagePullSecrets)`](#fn-specwithimagepullsecrets)
  * [`fn withImagePullSecretsMixin(imagePullSecrets)`](#fn-specwithimagepullsecretsmixin)
  * [`fn withInitContainers(initContainers)`](#fn-specwithinitcontainers)
  * [`fn withInitContainersMixin(initContainers)`](#fn-specwithinitcontainersmixin)
  * [`fn withMyCnf(myCnf)`](#fn-specwithmycnf)
  * [`fn withNodeSelector(nodeSelector)`](#fn-specwithnodeselector)
  * [`fn withNodeSelectorMixin(nodeSelector)`](#fn-specwithnodeselectormixin)
  * [`fn withPort(port)`](#fn-specwithport)
  * [`fn withPriorityClassName(priorityClassName)`](#fn-specwithpriorityclassname)
  * [`fn withReplicas(replicas)`](#fn-specwithreplicas)
  * [`fn withReplicasAllowEvenNumber(replicasAllowEvenNumber)`](#fn-specwithreplicasallowevennumber)
  * [`fn withRootEmptyPassword(rootEmptyPassword)`](#fn-specwithrootemptypassword)
  * [`fn withServiceAccountName(serviceAccountName)`](#fn-specwithserviceaccountname)
  * [`fn withServicePorts(servicePorts)`](#fn-specwithserviceports)
  * [`fn withServicePortsMixin(servicePorts)`](#fn-specwithserviceportsmixin)
  * [`fn withSidecarContainers(sidecarContainers)`](#fn-specwithsidecarcontainers)
  * [`fn withSidecarContainersMixin(sidecarContainers)`](#fn-specwithsidecarcontainersmixin)
  * [`fn withSuspend(suspend)`](#fn-specwithsuspend)
  * [`fn withTimeZone(timeZone)`](#fn-specwithtimezone)
  * [`fn withTolerations(tolerations)`](#fn-specwithtolerations)
  * [`fn withTolerationsMixin(tolerations)`](#fn-specwithtolerationsmixin)
  * [`fn withTopologySpreadConstraints(topologySpreadConstraints)`](#fn-specwithtopologyspreadconstraints)
  * [`fn withTopologySpreadConstraintsMixin(topologySpreadConstraints)`](#fn-specwithtopologyspreadconstraintsmixin)
  * [`fn withUsername(username)`](#fn-specwithusername)
  * [`fn withVolumeMounts(volumeMounts)`](#fn-specwithvolumemounts)
  * [`fn withVolumeMountsMixin(volumeMounts)`](#fn-specwithvolumemountsmixin)
  * [`fn withVolumes(volumes)`](#fn-specwithvolumes)
  * [`fn withVolumesMixin(volumes)`](#fn-specwithvolumesmixin)
  * [`obj spec.affinity`](#obj-specaffinity)
    * [`fn withAntiAffinityEnabled(antiAffinityEnabled)`](#fn-specaffinitywithantiaffinityenabled)
    * [`obj spec.affinity.nodeAffinity`](#obj-specaffinitynodeaffinity)
      * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specaffinitynodeaffinitywithpreferredduringschedulingignoredduringexecution)
      * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specaffinitynodeaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
      * [`obj spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecution)
        * [`fn withWeight(weight)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionwithweight)
        * [`obj spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference`](#obj-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreference)
          * [`fn withMatchExpressions(matchExpressions)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressions)
          * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressionsmixin)
          * [`fn withMatchFields(matchFields)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfields)
          * [`fn withMatchFieldsMixin(matchFields)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfieldsmixin)
          * [`obj spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions`](#obj-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressions)
            * [`fn withKey(key)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithkey)
            * [`fn withOperator(operator)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithoperator)
            * [`fn withValues(values)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvalues)
            * [`fn withValuesMixin(values)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvaluesmixin)
          * [`obj spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields`](#obj-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfields)
            * [`fn withKey(key)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithkey)
            * [`fn withOperator(operator)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithoperator)
            * [`fn withValues(values)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvalues)
            * [`fn withValuesMixin(values)`](#fn-specaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvaluesmixin)
      * [`obj spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecution)
        * [`fn withNodeSelectorTerms(nodeSelectorTerms)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectorterms)
        * [`fn withNodeSelectorTermsMixin(nodeSelectorTerms)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectortermsmixin)
        * [`obj spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms`](#obj-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectorterms)
          * [`fn withMatchExpressions(matchExpressions)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressions)
          * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressionsmixin)
          * [`fn withMatchFields(matchFields)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfields)
          * [`fn withMatchFieldsMixin(matchFields)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfieldsmixin)
          * [`obj spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions`](#obj-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressions)
            * [`fn withKey(key)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithkey)
            * [`fn withOperator(operator)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithoperator)
            * [`fn withValues(values)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvalues)
            * [`fn withValuesMixin(values)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvaluesmixin)
          * [`obj spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields`](#obj-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfields)
            * [`fn withKey(key)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithkey)
            * [`fn withOperator(operator)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithoperator)
            * [`fn withValues(values)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvalues)
            * [`fn withValuesMixin(values)`](#fn-specaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvaluesmixin)
    * [`obj spec.affinity.podAntiAffinity`](#obj-specaffinitypodantiaffinity)
      * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specaffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecution)
      * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specaffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
      * [`fn withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specaffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecution)
      * [`fn withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specaffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecutionmixin)
      * [`obj spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecution)
        * [`fn withWeight(weight)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionwithweight)
        * [`obj spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm`](#obj-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinityterm)
          * [`fn withTopologyKey(topologyKey)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermwithtopologykey)
          * [`obj spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector`](#obj-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselector)
            * [`fn withMatchExpressions(matchExpressions)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressions)
            * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressionsmixin)
            * [`fn withMatchLabels(matchLabels)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabels)
            * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabelsmixin)
            * [`obj spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions`](#obj-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressions)
              * [`fn withKey(key)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithkey)
              * [`fn withOperator(operator)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithoperator)
              * [`fn withValues(values)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvalues)
              * [`fn withValuesMixin(values)`](#fn-specaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvaluesmixin)
      * [`obj spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecution)
        * [`fn withTopologyKey(topologyKey)`](#fn-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionwithtopologykey)
        * [`obj spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector`](#obj-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselector)
          * [`fn withMatchExpressions(matchExpressions)`](#fn-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressions)
          * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressionsmixin)
          * [`fn withMatchLabels(matchLabels)`](#fn-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabels)
          * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabelsmixin)
          * [`obj spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions`](#obj-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressions)
            * [`fn withKey(key)`](#fn-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithkey)
            * [`fn withOperator(operator)`](#fn-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithoperator)
            * [`fn withValues(values)`](#fn-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvalues)
            * [`fn withValuesMixin(values)`](#fn-specaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvaluesmixin)
  * [`obj spec.bootstrapFrom`](#obj-specbootstrapfrom)
    * [`fn withBackupContentType(backupContentType)`](#fn-specbootstrapfromwithbackupcontenttype)
    * [`fn withTargetRecoveryTime(targetRecoveryTime)`](#fn-specbootstrapfromwithtargetrecoverytime)
    * [`obj spec.bootstrapFrom.backupRef`](#obj-specbootstrapfrombackupref)
      * [`fn withKind(kind)`](#fn-specbootstrapfrombackuprefwithkind)
      * [`fn withName(name)`](#fn-specbootstrapfrombackuprefwithname)
    * [`obj spec.bootstrapFrom.restoreJob`](#obj-specbootstrapfromrestorejob)
      * [`fn withArgs(args)`](#fn-specbootstrapfromrestorejobwithargs)
      * [`fn withArgsMixin(args)`](#fn-specbootstrapfromrestorejobwithargsmixin)
      * [`fn withNodeSelector(nodeSelector)`](#fn-specbootstrapfromrestorejobwithnodeselector)
      * [`fn withNodeSelectorMixin(nodeSelector)`](#fn-specbootstrapfromrestorejobwithnodeselectormixin)
      * [`fn withTolerations(tolerations)`](#fn-specbootstrapfromrestorejobwithtolerations)
      * [`fn withTolerationsMixin(tolerations)`](#fn-specbootstrapfromrestorejobwithtolerationsmixin)
      * [`obj spec.bootstrapFrom.restoreJob.affinity`](#obj-specbootstrapfromrestorejobaffinity)
        * [`fn withAntiAffinityEnabled(antiAffinityEnabled)`](#fn-specbootstrapfromrestorejobaffinitywithantiaffinityenabled)
        * [`obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity`](#obj-specbootstrapfromrestorejobaffinitynodeaffinity)
          * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitywithpreferredduringschedulingignoredduringexecution)
          * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
          * [`obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecution)
            * [`fn withWeight(weight)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionwithweight)
            * [`obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference`](#obj-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreference)
              * [`fn withMatchExpressions(matchExpressions)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressions)
              * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressionsmixin)
              * [`fn withMatchFields(matchFields)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfields)
              * [`fn withMatchFieldsMixin(matchFields)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfieldsmixin)
              * [`obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions`](#obj-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressions)
                * [`fn withKey(key)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithkey)
                * [`fn withOperator(operator)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithoperator)
                * [`fn withValues(values)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvaluesmixin)
              * [`obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields`](#obj-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfields)
                * [`fn withKey(key)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithkey)
                * [`fn withOperator(operator)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithoperator)
                * [`fn withValues(values)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvaluesmixin)
          * [`obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecution)
            * [`fn withNodeSelectorTerms(nodeSelectorTerms)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectorterms)
            * [`fn withNodeSelectorTermsMixin(nodeSelectorTerms)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectortermsmixin)
            * [`obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms`](#obj-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectorterms)
              * [`fn withMatchExpressions(matchExpressions)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressions)
              * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressionsmixin)
              * [`fn withMatchFields(matchFields)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfields)
              * [`fn withMatchFieldsMixin(matchFields)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfieldsmixin)
              * [`obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions`](#obj-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressions)
                * [`fn withKey(key)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithkey)
                * [`fn withOperator(operator)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithoperator)
                * [`fn withValues(values)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvaluesmixin)
              * [`obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields`](#obj-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfields)
                * [`fn withKey(key)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithkey)
                * [`fn withOperator(operator)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithoperator)
                * [`fn withValues(values)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specbootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvaluesmixin)
        * [`obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity`](#obj-specbootstrapfromrestorejobaffinitypodantiaffinity)
          * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecution)
          * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
          * [`fn withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecution)
          * [`fn withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecutionmixin)
          * [`obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecution)
            * [`fn withWeight(weight)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionwithweight)
            * [`obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm`](#obj-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinityterm)
              * [`fn withTopologyKey(topologyKey)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermwithtopologykey)
              * [`obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector`](#obj-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselector)
                * [`fn withMatchExpressions(matchExpressions)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressions)
                * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressionsmixin)
                * [`fn withMatchLabels(matchLabels)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabels)
                * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabelsmixin)
                * [`obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions`](#obj-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressions)
                  * [`fn withKey(key)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithkey)
                  * [`fn withOperator(operator)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithoperator)
                  * [`fn withValues(values)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvalues)
                  * [`fn withValuesMixin(values)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvaluesmixin)
          * [`obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecution)
            * [`fn withTopologyKey(topologyKey)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionwithtopologykey)
            * [`obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector`](#obj-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselector)
              * [`fn withMatchExpressions(matchExpressions)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressions)
              * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressionsmixin)
              * [`fn withMatchLabels(matchLabels)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabels)
              * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabelsmixin)
              * [`obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions`](#obj-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressions)
                * [`fn withKey(key)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithkey)
                * [`fn withOperator(operator)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithoperator)
                * [`fn withValues(values)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specbootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvaluesmixin)
      * [`obj spec.bootstrapFrom.restoreJob.metadata`](#obj-specbootstrapfromrestorejobmetadata)
        * [`fn withAnnotations(annotations)`](#fn-specbootstrapfromrestorejobmetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specbootstrapfromrestorejobmetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specbootstrapfromrestorejobmetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specbootstrapfromrestorejobmetadatawithlabelsmixin)
      * [`obj spec.bootstrapFrom.restoreJob.resources`](#obj-specbootstrapfromrestorejobresources)
        * [`fn withLimits(limits)`](#fn-specbootstrapfromrestorejobresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specbootstrapfromrestorejobresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specbootstrapfromrestorejobresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specbootstrapfromrestorejobresourceswithrequestsmixin)
      * [`obj spec.bootstrapFrom.restoreJob.tolerations`](#obj-specbootstrapfromrestorejobtolerations)
        * [`fn withEffect(effect)`](#fn-specbootstrapfromrestorejobtolerationswitheffect)
        * [`fn withKey(key)`](#fn-specbootstrapfromrestorejobtolerationswithkey)
        * [`fn withOperator(operator)`](#fn-specbootstrapfromrestorejobtolerationswithoperator)
        * [`fn withTolerationSeconds(tolerationSeconds)`](#fn-specbootstrapfromrestorejobtolerationswithtolerationseconds)
        * [`fn withValue(value)`](#fn-specbootstrapfromrestorejobtolerationswithvalue)
    * [`obj spec.bootstrapFrom.s3`](#obj-specbootstrapfroms3)
      * [`fn withBucket(bucket)`](#fn-specbootstrapfroms3withbucket)
      * [`fn withEndpoint(endpoint)`](#fn-specbootstrapfroms3withendpoint)
      * [`fn withPrefix(prefix)`](#fn-specbootstrapfroms3withprefix)
      * [`fn withRegion(region)`](#fn-specbootstrapfroms3withregion)
      * [`obj spec.bootstrapFrom.s3.accessKeyIdSecretKeyRef`](#obj-specbootstrapfroms3accesskeyidsecretkeyref)
        * [`fn withKey(key)`](#fn-specbootstrapfroms3accesskeyidsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specbootstrapfroms3accesskeyidsecretkeyrefwithname)
      * [`obj spec.bootstrapFrom.s3.secretAccessKeySecretKeyRef`](#obj-specbootstrapfroms3secretaccesskeysecretkeyref)
        * [`fn withKey(key)`](#fn-specbootstrapfroms3secretaccesskeysecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specbootstrapfroms3secretaccesskeysecretkeyrefwithname)
      * [`obj spec.bootstrapFrom.s3.sessionTokenSecretKeyRef`](#obj-specbootstrapfroms3sessiontokensecretkeyref)
        * [`fn withKey(key)`](#fn-specbootstrapfroms3sessiontokensecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specbootstrapfroms3sessiontokensecretkeyrefwithname)
      * [`obj spec.bootstrapFrom.s3.tls`](#obj-specbootstrapfroms3tls)
        * [`fn withEnabled(enabled)`](#fn-specbootstrapfroms3tlswithenabled)
        * [`obj spec.bootstrapFrom.s3.tls.caSecretKeyRef`](#obj-specbootstrapfroms3tlscasecretkeyref)
          * [`fn withKey(key)`](#fn-specbootstrapfroms3tlscasecretkeyrefwithkey)
          * [`fn withName(name)`](#fn-specbootstrapfroms3tlscasecretkeyrefwithname)
    * [`obj spec.bootstrapFrom.stagingStorage`](#obj-specbootstrapfromstagingstorage)
      * [`obj spec.bootstrapFrom.stagingStorage.persistentVolumeClaim`](#obj-specbootstrapfromstagingstoragepersistentvolumeclaim)
        * [`fn withAccessModes(accessModes)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimwithaccessmodes)
        * [`fn withAccessModesMixin(accessModes)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimwithaccessmodesmixin)
        * [`fn withStorageClassName(storageClassName)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimwithstorageclassname)
        * [`obj spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.resources`](#obj-specbootstrapfromstagingstoragepersistentvolumeclaimresources)
          * [`fn withLimits(limits)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimresourceswithlimits)
          * [`fn withLimitsMixin(limits)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimresourceswithlimitsmixin)
          * [`fn withRequests(requests)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimresourceswithrequests)
          * [`fn withRequestsMixin(requests)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimresourceswithrequestsmixin)
        * [`obj spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector`](#obj-specbootstrapfromstagingstoragepersistentvolumeclaimselector)
          * [`fn withMatchExpressions(matchExpressions)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimselectorwithmatchexpressions)
          * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimselectorwithmatchexpressionsmixin)
          * [`fn withMatchLabels(matchLabels)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimselectorwithmatchlabels)
          * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimselectorwithmatchlabelsmixin)
          * [`obj spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.matchExpressions`](#obj-specbootstrapfromstagingstoragepersistentvolumeclaimselectormatchexpressions)
            * [`fn withKey(key)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimselectormatchexpressionswithkey)
            * [`fn withOperator(operator)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimselectormatchexpressionswithoperator)
            * [`fn withValues(values)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimselectormatchexpressionswithvalues)
            * [`fn withValuesMixin(values)`](#fn-specbootstrapfromstagingstoragepersistentvolumeclaimselectormatchexpressionswithvaluesmixin)
      * [`obj spec.bootstrapFrom.stagingStorage.volume`](#obj-specbootstrapfromstagingstoragevolume)
        * [`obj spec.bootstrapFrom.stagingStorage.volume.csi`](#obj-specbootstrapfromstagingstoragevolumecsi)
          * [`fn withDriver(driver)`](#fn-specbootstrapfromstagingstoragevolumecsiwithdriver)
          * [`fn withFsType(fsType)`](#fn-specbootstrapfromstagingstoragevolumecsiwithfstype)
          * [`fn withReadOnly(readOnly)`](#fn-specbootstrapfromstagingstoragevolumecsiwithreadonly)
          * [`fn withVolumeAttributes(volumeAttributes)`](#fn-specbootstrapfromstagingstoragevolumecsiwithvolumeattributes)
          * [`fn withVolumeAttributesMixin(volumeAttributes)`](#fn-specbootstrapfromstagingstoragevolumecsiwithvolumeattributesmixin)
          * [`obj spec.bootstrapFrom.stagingStorage.volume.csi.nodePublishSecretRef`](#obj-specbootstrapfromstagingstoragevolumecsinodepublishsecretref)
            * [`fn withName(name)`](#fn-specbootstrapfromstagingstoragevolumecsinodepublishsecretrefwithname)
        * [`obj spec.bootstrapFrom.stagingStorage.volume.emptyDir`](#obj-specbootstrapfromstagingstoragevolumeemptydir)
          * [`fn withMedium(medium)`](#fn-specbootstrapfromstagingstoragevolumeemptydirwithmedium)
          * [`fn withSizeLimit(sizeLimit)`](#fn-specbootstrapfromstagingstoragevolumeemptydirwithsizelimit)
        * [`obj spec.bootstrapFrom.stagingStorage.volume.hostPath`](#obj-specbootstrapfromstagingstoragevolumehostpath)
          * [`fn withPath(path)`](#fn-specbootstrapfromstagingstoragevolumehostpathwithpath)
          * [`fn withType(type)`](#fn-specbootstrapfromstagingstoragevolumehostpathwithtype)
        * [`obj spec.bootstrapFrom.stagingStorage.volume.nfs`](#obj-specbootstrapfromstagingstoragevolumenfs)
          * [`fn withPath(path)`](#fn-specbootstrapfromstagingstoragevolumenfswithpath)
          * [`fn withReadOnly(readOnly)`](#fn-specbootstrapfromstagingstoragevolumenfswithreadonly)
          * [`fn withServer(server)`](#fn-specbootstrapfromstagingstoragevolumenfswithserver)
        * [`obj spec.bootstrapFrom.stagingStorage.volume.persistentVolumeClaim`](#obj-specbootstrapfromstagingstoragevolumepersistentvolumeclaim)
          * [`fn withClaimName(claimName)`](#fn-specbootstrapfromstagingstoragevolumepersistentvolumeclaimwithclaimname)
          * [`fn withReadOnly(readOnly)`](#fn-specbootstrapfromstagingstoragevolumepersistentvolumeclaimwithreadonly)
    * [`obj spec.bootstrapFrom.volume`](#obj-specbootstrapfromvolume)
      * [`obj spec.bootstrapFrom.volume.csi`](#obj-specbootstrapfromvolumecsi)
        * [`fn withDriver(driver)`](#fn-specbootstrapfromvolumecsiwithdriver)
        * [`fn withFsType(fsType)`](#fn-specbootstrapfromvolumecsiwithfstype)
        * [`fn withReadOnly(readOnly)`](#fn-specbootstrapfromvolumecsiwithreadonly)
        * [`fn withVolumeAttributes(volumeAttributes)`](#fn-specbootstrapfromvolumecsiwithvolumeattributes)
        * [`fn withVolumeAttributesMixin(volumeAttributes)`](#fn-specbootstrapfromvolumecsiwithvolumeattributesmixin)
        * [`obj spec.bootstrapFrom.volume.csi.nodePublishSecretRef`](#obj-specbootstrapfromvolumecsinodepublishsecretref)
          * [`fn withName(name)`](#fn-specbootstrapfromvolumecsinodepublishsecretrefwithname)
      * [`obj spec.bootstrapFrom.volume.emptyDir`](#obj-specbootstrapfromvolumeemptydir)
        * [`fn withMedium(medium)`](#fn-specbootstrapfromvolumeemptydirwithmedium)
        * [`fn withSizeLimit(sizeLimit)`](#fn-specbootstrapfromvolumeemptydirwithsizelimit)
      * [`obj spec.bootstrapFrom.volume.hostPath`](#obj-specbootstrapfromvolumehostpath)
        * [`fn withPath(path)`](#fn-specbootstrapfromvolumehostpathwithpath)
        * [`fn withType(type)`](#fn-specbootstrapfromvolumehostpathwithtype)
      * [`obj spec.bootstrapFrom.volume.nfs`](#obj-specbootstrapfromvolumenfs)
        * [`fn withPath(path)`](#fn-specbootstrapfromvolumenfswithpath)
        * [`fn withReadOnly(readOnly)`](#fn-specbootstrapfromvolumenfswithreadonly)
        * [`fn withServer(server)`](#fn-specbootstrapfromvolumenfswithserver)
      * [`obj spec.bootstrapFrom.volume.persistentVolumeClaim`](#obj-specbootstrapfromvolumepersistentvolumeclaim)
        * [`fn withClaimName(claimName)`](#fn-specbootstrapfromvolumepersistentvolumeclaimwithclaimname)
        * [`fn withReadOnly(readOnly)`](#fn-specbootstrapfromvolumepersistentvolumeclaimwithreadonly)
    * [`obj spec.bootstrapFrom.volumeSnapshotRef`](#obj-specbootstrapfromvolumesnapshotref)
      * [`fn withName(name)`](#fn-specbootstrapfromvolumesnapshotrefwithname)
  * [`obj spec.connection`](#obj-specconnection)
    * [`fn withParams(params)`](#fn-specconnectionwithparams)
    * [`fn withParamsMixin(params)`](#fn-specconnectionwithparamsmixin)
    * [`fn withPort(port)`](#fn-specconnectionwithport)
    * [`fn withSecretName(secretName)`](#fn-specconnectionwithsecretname)
    * [`fn withServiceName(serviceName)`](#fn-specconnectionwithservicename)
    * [`obj spec.connection.healthCheck`](#obj-specconnectionhealthcheck)
      * [`fn withInterval(interval)`](#fn-specconnectionhealthcheckwithinterval)
      * [`fn withRetryInterval(retryInterval)`](#fn-specconnectionhealthcheckwithretryinterval)
    * [`obj spec.connection.secretTemplate`](#obj-specconnectionsecrettemplate)
      * [`fn withDatabaseKey(databaseKey)`](#fn-specconnectionsecrettemplatewithdatabasekey)
      * [`fn withFormat(format)`](#fn-specconnectionsecrettemplatewithformat)
      * [`fn withHostKey(hostKey)`](#fn-specconnectionsecrettemplatewithhostkey)
      * [`fn withKey(key)`](#fn-specconnectionsecrettemplatewithkey)
      * [`fn withPasswordKey(passwordKey)`](#fn-specconnectionsecrettemplatewithpasswordkey)
      * [`fn withPortKey(portKey)`](#fn-specconnectionsecrettemplatewithportkey)
      * [`fn withUsernameKey(usernameKey)`](#fn-specconnectionsecrettemplatewithusernamekey)
      * [`obj spec.connection.secretTemplate.metadata`](#obj-specconnectionsecrettemplatemetadata)
        * [`fn withAnnotations(annotations)`](#fn-specconnectionsecrettemplatemetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specconnectionsecrettemplatemetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specconnectionsecrettemplatemetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specconnectionsecrettemplatemetadatawithlabelsmixin)
  * [`obj spec.env`](#obj-specenv)
    * [`fn withName(name)`](#fn-specenvwithname)
    * [`fn withValue(value)`](#fn-specenvwithvalue)
    * [`obj spec.env.valueFrom`](#obj-specenvvaluefrom)
      * [`obj spec.env.valueFrom.configMapKeyRef`](#obj-specenvvaluefromconfigmapkeyref)
        * [`fn withKey(key)`](#fn-specenvvaluefromconfigmapkeyrefwithkey)
        * [`fn withName(name)`](#fn-specenvvaluefromconfigmapkeyrefwithname)
      * [`obj spec.env.valueFrom.fieldRef`](#obj-specenvvaluefromfieldref)
        * [`fn withApiVersion(apiVersion)`](#fn-specenvvaluefromfieldrefwithapiversion)
        * [`fn withFieldPath(fieldPath)`](#fn-specenvvaluefromfieldrefwithfieldpath)
      * [`obj spec.env.valueFrom.secretKeyRef`](#obj-specenvvaluefromsecretkeyref)
        * [`fn withKey(key)`](#fn-specenvvaluefromsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specenvvaluefromsecretkeyrefwithname)
  * [`obj spec.envFrom`](#obj-specenvfrom)
    * [`fn withPrefix(prefix)`](#fn-specenvfromwithprefix)
    * [`obj spec.envFrom.configMapRef`](#obj-specenvfromconfigmapref)
      * [`fn withName(name)`](#fn-specenvfromconfigmaprefwithname)
    * [`obj spec.envFrom.secretRef`](#obj-specenvfromsecretref)
      * [`fn withName(name)`](#fn-specenvfromsecretrefwithname)
  * [`obj spec.galera`](#obj-specgalera)
    * [`fn withAvailableWhenDonor(availableWhenDonor)`](#fn-specgalerawithavailablewhendonor)
    * [`fn withEnabled(enabled)`](#fn-specgalerawithenabled)
    * [`fn withGaleraLibPath(galeraLibPath)`](#fn-specgalerawithgaleralibpath)
    * [`fn withProviderOptions(providerOptions)`](#fn-specgalerawithprovideroptions)
    * [`fn withProviderOptionsMixin(providerOptions)`](#fn-specgalerawithprovideroptionsmixin)
    * [`fn withReplicaThreads(replicaThreads)`](#fn-specgalerawithreplicathreads)
    * [`fn withSst(sst)`](#fn-specgalerawithsst)
    * [`obj spec.galera.agent`](#obj-specgaleraagent)
      * [`fn withArgs(args)`](#fn-specgaleraagentwithargs)
      * [`fn withArgsMixin(args)`](#fn-specgaleraagentwithargsmixin)
      * [`fn withCommand(command)`](#fn-specgaleraagentwithcommand)
      * [`fn withCommandMixin(command)`](#fn-specgaleraagentwithcommandmixin)
      * [`fn withEnv(env)`](#fn-specgaleraagentwithenv)
      * [`fn withEnvFrom(envFrom)`](#fn-specgaleraagentwithenvfrom)
      * [`fn withEnvFromMixin(envFrom)`](#fn-specgaleraagentwithenvfrommixin)
      * [`fn withEnvMixin(env)`](#fn-specgaleraagentwithenvmixin)
      * [`fn withGracefulShutdownTimeout(gracefulShutdownTimeout)`](#fn-specgaleraagentwithgracefulshutdowntimeout)
      * [`fn withImage(image)`](#fn-specgaleraagentwithimage)
      * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specgaleraagentwithimagepullpolicy)
      * [`fn withPort(port)`](#fn-specgaleraagentwithport)
      * [`fn withProbePort(probePort)`](#fn-specgaleraagentwithprobeport)
      * [`fn withVolumeMounts(volumeMounts)`](#fn-specgaleraagentwithvolumemounts)
      * [`fn withVolumeMountsMixin(volumeMounts)`](#fn-specgaleraagentwithvolumemountsmixin)
      * [`obj spec.galera.agent.basicAuth`](#obj-specgaleraagentbasicauth)
        * [`fn withEnabled(enabled)`](#fn-specgaleraagentbasicauthwithenabled)
        * [`fn withUsername(username)`](#fn-specgaleraagentbasicauthwithusername)
        * [`obj spec.galera.agent.basicAuth.passwordSecretKeyRef`](#obj-specgaleraagentbasicauthpasswordsecretkeyref)
          * [`fn withGenerate(generate)`](#fn-specgaleraagentbasicauthpasswordsecretkeyrefwithgenerate)
          * [`fn withKey(key)`](#fn-specgaleraagentbasicauthpasswordsecretkeyrefwithkey)
          * [`fn withName(name)`](#fn-specgaleraagentbasicauthpasswordsecretkeyrefwithname)
      * [`obj spec.galera.agent.env`](#obj-specgaleraagentenv)
        * [`fn withName(name)`](#fn-specgaleraagentenvwithname)
        * [`fn withValue(value)`](#fn-specgaleraagentenvwithvalue)
        * [`obj spec.galera.agent.env.valueFrom`](#obj-specgaleraagentenvvaluefrom)
          * [`obj spec.galera.agent.env.valueFrom.configMapKeyRef`](#obj-specgaleraagentenvvaluefromconfigmapkeyref)
            * [`fn withKey(key)`](#fn-specgaleraagentenvvaluefromconfigmapkeyrefwithkey)
            * [`fn withName(name)`](#fn-specgaleraagentenvvaluefromconfigmapkeyrefwithname)
          * [`obj spec.galera.agent.env.valueFrom.fieldRef`](#obj-specgaleraagentenvvaluefromfieldref)
            * [`fn withApiVersion(apiVersion)`](#fn-specgaleraagentenvvaluefromfieldrefwithapiversion)
            * [`fn withFieldPath(fieldPath)`](#fn-specgaleraagentenvvaluefromfieldrefwithfieldpath)
          * [`obj spec.galera.agent.env.valueFrom.secretKeyRef`](#obj-specgaleraagentenvvaluefromsecretkeyref)
            * [`fn withKey(key)`](#fn-specgaleraagentenvvaluefromsecretkeyrefwithkey)
            * [`fn withName(name)`](#fn-specgaleraagentenvvaluefromsecretkeyrefwithname)
      * [`obj spec.galera.agent.envFrom`](#obj-specgaleraagentenvfrom)
        * [`fn withPrefix(prefix)`](#fn-specgaleraagentenvfromwithprefix)
        * [`obj spec.galera.agent.envFrom.configMapRef`](#obj-specgaleraagentenvfromconfigmapref)
          * [`fn withName(name)`](#fn-specgaleraagentenvfromconfigmaprefwithname)
        * [`obj spec.galera.agent.envFrom.secretRef`](#obj-specgaleraagentenvfromsecretref)
          * [`fn withName(name)`](#fn-specgaleraagentenvfromsecretrefwithname)
      * [`obj spec.galera.agent.kubernetesAuth`](#obj-specgaleraagentkubernetesauth)
        * [`fn withAuthDelegatorRoleName(authDelegatorRoleName)`](#fn-specgaleraagentkubernetesauthwithauthdelegatorrolename)
        * [`fn withEnabled(enabled)`](#fn-specgaleraagentkubernetesauthwithenabled)
      * [`obj spec.galera.agent.livenessProbe`](#obj-specgaleraagentlivenessprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specgaleraagentlivenessprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specgaleraagentlivenessprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specgaleraagentlivenessprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specgaleraagentlivenessprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specgaleraagentlivenessprobewithtimeoutseconds)
        * [`obj spec.galera.agent.livenessProbe.exec`](#obj-specgaleraagentlivenessprobeexec)
          * [`fn withCommand(command)`](#fn-specgaleraagentlivenessprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specgaleraagentlivenessprobeexecwithcommandmixin)
        * [`obj spec.galera.agent.livenessProbe.httpGet`](#obj-specgaleraagentlivenessprobehttpget)
          * [`fn withHost(host)`](#fn-specgaleraagentlivenessprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specgaleraagentlivenessprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specgaleraagentlivenessprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specgaleraagentlivenessprobehttpgetwithscheme)
        * [`obj spec.galera.agent.livenessProbe.tcpSocket`](#obj-specgaleraagentlivenessprobetcpsocket)
          * [`fn withHost(host)`](#fn-specgaleraagentlivenessprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specgaleraagentlivenessprobetcpsocketwithport)
      * [`obj spec.galera.agent.readinessProbe`](#obj-specgaleraagentreadinessprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specgaleraagentreadinessprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specgaleraagentreadinessprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specgaleraagentreadinessprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specgaleraagentreadinessprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specgaleraagentreadinessprobewithtimeoutseconds)
        * [`obj spec.galera.agent.readinessProbe.exec`](#obj-specgaleraagentreadinessprobeexec)
          * [`fn withCommand(command)`](#fn-specgaleraagentreadinessprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specgaleraagentreadinessprobeexecwithcommandmixin)
        * [`obj spec.galera.agent.readinessProbe.httpGet`](#obj-specgaleraagentreadinessprobehttpget)
          * [`fn withHost(host)`](#fn-specgaleraagentreadinessprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specgaleraagentreadinessprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specgaleraagentreadinessprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specgaleraagentreadinessprobehttpgetwithscheme)
        * [`obj spec.galera.agent.readinessProbe.tcpSocket`](#obj-specgaleraagentreadinessprobetcpsocket)
          * [`fn withHost(host)`](#fn-specgaleraagentreadinessprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specgaleraagentreadinessprobetcpsocketwithport)
      * [`obj spec.galera.agent.resources`](#obj-specgaleraagentresources)
        * [`fn withLimits(limits)`](#fn-specgaleraagentresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specgaleraagentresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specgaleraagentresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specgaleraagentresourceswithrequestsmixin)
      * [`obj spec.galera.agent.securityContext`](#obj-specgaleraagentsecuritycontext)
        * [`fn withAllowPrivilegeEscalation(allowPrivilegeEscalation)`](#fn-specgaleraagentsecuritycontextwithallowprivilegeescalation)
        * [`fn withPrivileged(privileged)`](#fn-specgaleraagentsecuritycontextwithprivileged)
        * [`fn withReadOnlyRootFilesystem(readOnlyRootFilesystem)`](#fn-specgaleraagentsecuritycontextwithreadonlyrootfilesystem)
        * [`fn withRunAsGroup(runAsGroup)`](#fn-specgaleraagentsecuritycontextwithrunasgroup)
        * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specgaleraagentsecuritycontextwithrunasnonroot)
        * [`fn withRunAsUser(runAsUser)`](#fn-specgaleraagentsecuritycontextwithrunasuser)
        * [`obj spec.galera.agent.securityContext.capabilities`](#obj-specgaleraagentsecuritycontextcapabilities)
          * [`fn withAdd(add)`](#fn-specgaleraagentsecuritycontextcapabilitieswithadd)
          * [`fn withAddMixin(add)`](#fn-specgaleraagentsecuritycontextcapabilitieswithaddmixin)
          * [`fn withDrop(drop)`](#fn-specgaleraagentsecuritycontextcapabilitieswithdrop)
          * [`fn withDropMixin(drop)`](#fn-specgaleraagentsecuritycontextcapabilitieswithdropmixin)
      * [`obj spec.galera.agent.startupProbe`](#obj-specgaleraagentstartupprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specgaleraagentstartupprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specgaleraagentstartupprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specgaleraagentstartupprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specgaleraagentstartupprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specgaleraagentstartupprobewithtimeoutseconds)
        * [`obj spec.galera.agent.startupProbe.exec`](#obj-specgaleraagentstartupprobeexec)
          * [`fn withCommand(command)`](#fn-specgaleraagentstartupprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specgaleraagentstartupprobeexecwithcommandmixin)
        * [`obj spec.galera.agent.startupProbe.httpGet`](#obj-specgaleraagentstartupprobehttpget)
          * [`fn withHost(host)`](#fn-specgaleraagentstartupprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specgaleraagentstartupprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specgaleraagentstartupprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specgaleraagentstartupprobehttpgetwithscheme)
        * [`obj spec.galera.agent.startupProbe.tcpSocket`](#obj-specgaleraagentstartupprobetcpsocket)
          * [`fn withHost(host)`](#fn-specgaleraagentstartupprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specgaleraagentstartupprobetcpsocketwithport)
      * [`obj spec.galera.agent.volumeMounts`](#obj-specgaleraagentvolumemounts)
        * [`fn withMountPath(mountPath)`](#fn-specgaleraagentvolumemountswithmountpath)
        * [`fn withName(name)`](#fn-specgaleraagentvolumemountswithname)
        * [`fn withReadOnly(readOnly)`](#fn-specgaleraagentvolumemountswithreadonly)
        * [`fn withSubPath(subPath)`](#fn-specgaleraagentvolumemountswithsubpath)
    * [`obj spec.galera.config`](#obj-specgaleraconfig)
      * [`fn withReuseStorageVolume(reuseStorageVolume)`](#fn-specgaleraconfigwithreusestoragevolume)
      * [`obj spec.galera.config.volumeClaimTemplate`](#obj-specgaleraconfigvolumeclaimtemplate)
        * [`fn withAccessModes(accessModes)`](#fn-specgaleraconfigvolumeclaimtemplatewithaccessmodes)
        * [`fn withAccessModesMixin(accessModes)`](#fn-specgaleraconfigvolumeclaimtemplatewithaccessmodesmixin)
        * [`fn withStorageClassName(storageClassName)`](#fn-specgaleraconfigvolumeclaimtemplatewithstorageclassname)
        * [`obj spec.galera.config.volumeClaimTemplate.metadata`](#obj-specgaleraconfigvolumeclaimtemplatemetadata)
          * [`fn withAnnotations(annotations)`](#fn-specgaleraconfigvolumeclaimtemplatemetadatawithannotations)
          * [`fn withAnnotationsMixin(annotations)`](#fn-specgaleraconfigvolumeclaimtemplatemetadatawithannotationsmixin)
          * [`fn withLabels(labels)`](#fn-specgaleraconfigvolumeclaimtemplatemetadatawithlabels)
          * [`fn withLabelsMixin(labels)`](#fn-specgaleraconfigvolumeclaimtemplatemetadatawithlabelsmixin)
        * [`obj spec.galera.config.volumeClaimTemplate.resources`](#obj-specgaleraconfigvolumeclaimtemplateresources)
          * [`fn withLimits(limits)`](#fn-specgaleraconfigvolumeclaimtemplateresourceswithlimits)
          * [`fn withLimitsMixin(limits)`](#fn-specgaleraconfigvolumeclaimtemplateresourceswithlimitsmixin)
          * [`fn withRequests(requests)`](#fn-specgaleraconfigvolumeclaimtemplateresourceswithrequests)
          * [`fn withRequestsMixin(requests)`](#fn-specgaleraconfigvolumeclaimtemplateresourceswithrequestsmixin)
        * [`obj spec.galera.config.volumeClaimTemplate.selector`](#obj-specgaleraconfigvolumeclaimtemplateselector)
          * [`fn withMatchExpressions(matchExpressions)`](#fn-specgaleraconfigvolumeclaimtemplateselectorwithmatchexpressions)
          * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specgaleraconfigvolumeclaimtemplateselectorwithmatchexpressionsmixin)
          * [`fn withMatchLabels(matchLabels)`](#fn-specgaleraconfigvolumeclaimtemplateselectorwithmatchlabels)
          * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specgaleraconfigvolumeclaimtemplateselectorwithmatchlabelsmixin)
          * [`obj spec.galera.config.volumeClaimTemplate.selector.matchExpressions`](#obj-specgaleraconfigvolumeclaimtemplateselectormatchexpressions)
            * [`fn withKey(key)`](#fn-specgaleraconfigvolumeclaimtemplateselectormatchexpressionswithkey)
            * [`fn withOperator(operator)`](#fn-specgaleraconfigvolumeclaimtemplateselectormatchexpressionswithoperator)
            * [`fn withValues(values)`](#fn-specgaleraconfigvolumeclaimtemplateselectormatchexpressionswithvalues)
            * [`fn withValuesMixin(values)`](#fn-specgaleraconfigvolumeclaimtemplateselectormatchexpressionswithvaluesmixin)
    * [`obj spec.galera.initContainer`](#obj-specgalerainitcontainer)
      * [`fn withArgs(args)`](#fn-specgalerainitcontainerwithargs)
      * [`fn withArgsMixin(args)`](#fn-specgalerainitcontainerwithargsmixin)
      * [`fn withCommand(command)`](#fn-specgalerainitcontainerwithcommand)
      * [`fn withCommandMixin(command)`](#fn-specgalerainitcontainerwithcommandmixin)
      * [`fn withEnv(env)`](#fn-specgalerainitcontainerwithenv)
      * [`fn withEnvFrom(envFrom)`](#fn-specgalerainitcontainerwithenvfrom)
      * [`fn withEnvFromMixin(envFrom)`](#fn-specgalerainitcontainerwithenvfrommixin)
      * [`fn withEnvMixin(env)`](#fn-specgalerainitcontainerwithenvmixin)
      * [`fn withImage(image)`](#fn-specgalerainitcontainerwithimage)
      * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specgalerainitcontainerwithimagepullpolicy)
      * [`fn withVolumeMounts(volumeMounts)`](#fn-specgalerainitcontainerwithvolumemounts)
      * [`fn withVolumeMountsMixin(volumeMounts)`](#fn-specgalerainitcontainerwithvolumemountsmixin)
      * [`obj spec.galera.initContainer.env`](#obj-specgalerainitcontainerenv)
        * [`fn withName(name)`](#fn-specgalerainitcontainerenvwithname)
        * [`fn withValue(value)`](#fn-specgalerainitcontainerenvwithvalue)
        * [`obj spec.galera.initContainer.env.valueFrom`](#obj-specgalerainitcontainerenvvaluefrom)
          * [`obj spec.galera.initContainer.env.valueFrom.configMapKeyRef`](#obj-specgalerainitcontainerenvvaluefromconfigmapkeyref)
            * [`fn withKey(key)`](#fn-specgalerainitcontainerenvvaluefromconfigmapkeyrefwithkey)
            * [`fn withName(name)`](#fn-specgalerainitcontainerenvvaluefromconfigmapkeyrefwithname)
          * [`obj spec.galera.initContainer.env.valueFrom.fieldRef`](#obj-specgalerainitcontainerenvvaluefromfieldref)
            * [`fn withApiVersion(apiVersion)`](#fn-specgalerainitcontainerenvvaluefromfieldrefwithapiversion)
            * [`fn withFieldPath(fieldPath)`](#fn-specgalerainitcontainerenvvaluefromfieldrefwithfieldpath)
          * [`obj spec.galera.initContainer.env.valueFrom.secretKeyRef`](#obj-specgalerainitcontainerenvvaluefromsecretkeyref)
            * [`fn withKey(key)`](#fn-specgalerainitcontainerenvvaluefromsecretkeyrefwithkey)
            * [`fn withName(name)`](#fn-specgalerainitcontainerenvvaluefromsecretkeyrefwithname)
      * [`obj spec.galera.initContainer.envFrom`](#obj-specgalerainitcontainerenvfrom)
        * [`fn withPrefix(prefix)`](#fn-specgalerainitcontainerenvfromwithprefix)
        * [`obj spec.galera.initContainer.envFrom.configMapRef`](#obj-specgalerainitcontainerenvfromconfigmapref)
          * [`fn withName(name)`](#fn-specgalerainitcontainerenvfromconfigmaprefwithname)
        * [`obj spec.galera.initContainer.envFrom.secretRef`](#obj-specgalerainitcontainerenvfromsecretref)
          * [`fn withName(name)`](#fn-specgalerainitcontainerenvfromsecretrefwithname)
      * [`obj spec.galera.initContainer.livenessProbe`](#obj-specgalerainitcontainerlivenessprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specgalerainitcontainerlivenessprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specgalerainitcontainerlivenessprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specgalerainitcontainerlivenessprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specgalerainitcontainerlivenessprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specgalerainitcontainerlivenessprobewithtimeoutseconds)
        * [`obj spec.galera.initContainer.livenessProbe.exec`](#obj-specgalerainitcontainerlivenessprobeexec)
          * [`fn withCommand(command)`](#fn-specgalerainitcontainerlivenessprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specgalerainitcontainerlivenessprobeexecwithcommandmixin)
        * [`obj spec.galera.initContainer.livenessProbe.httpGet`](#obj-specgalerainitcontainerlivenessprobehttpget)
          * [`fn withHost(host)`](#fn-specgalerainitcontainerlivenessprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specgalerainitcontainerlivenessprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specgalerainitcontainerlivenessprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specgalerainitcontainerlivenessprobehttpgetwithscheme)
        * [`obj spec.galera.initContainer.livenessProbe.tcpSocket`](#obj-specgalerainitcontainerlivenessprobetcpsocket)
          * [`fn withHost(host)`](#fn-specgalerainitcontainerlivenessprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specgalerainitcontainerlivenessprobetcpsocketwithport)
      * [`obj spec.galera.initContainer.readinessProbe`](#obj-specgalerainitcontainerreadinessprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specgalerainitcontainerreadinessprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specgalerainitcontainerreadinessprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specgalerainitcontainerreadinessprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specgalerainitcontainerreadinessprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specgalerainitcontainerreadinessprobewithtimeoutseconds)
        * [`obj spec.galera.initContainer.readinessProbe.exec`](#obj-specgalerainitcontainerreadinessprobeexec)
          * [`fn withCommand(command)`](#fn-specgalerainitcontainerreadinessprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specgalerainitcontainerreadinessprobeexecwithcommandmixin)
        * [`obj spec.galera.initContainer.readinessProbe.httpGet`](#obj-specgalerainitcontainerreadinessprobehttpget)
          * [`fn withHost(host)`](#fn-specgalerainitcontainerreadinessprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specgalerainitcontainerreadinessprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specgalerainitcontainerreadinessprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specgalerainitcontainerreadinessprobehttpgetwithscheme)
        * [`obj spec.galera.initContainer.readinessProbe.tcpSocket`](#obj-specgalerainitcontainerreadinessprobetcpsocket)
          * [`fn withHost(host)`](#fn-specgalerainitcontainerreadinessprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specgalerainitcontainerreadinessprobetcpsocketwithport)
      * [`obj spec.galera.initContainer.resources`](#obj-specgalerainitcontainerresources)
        * [`fn withLimits(limits)`](#fn-specgalerainitcontainerresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specgalerainitcontainerresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specgalerainitcontainerresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specgalerainitcontainerresourceswithrequestsmixin)
      * [`obj spec.galera.initContainer.securityContext`](#obj-specgalerainitcontainersecuritycontext)
        * [`fn withAllowPrivilegeEscalation(allowPrivilegeEscalation)`](#fn-specgalerainitcontainersecuritycontextwithallowprivilegeescalation)
        * [`fn withPrivileged(privileged)`](#fn-specgalerainitcontainersecuritycontextwithprivileged)
        * [`fn withReadOnlyRootFilesystem(readOnlyRootFilesystem)`](#fn-specgalerainitcontainersecuritycontextwithreadonlyrootfilesystem)
        * [`fn withRunAsGroup(runAsGroup)`](#fn-specgalerainitcontainersecuritycontextwithrunasgroup)
        * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specgalerainitcontainersecuritycontextwithrunasnonroot)
        * [`fn withRunAsUser(runAsUser)`](#fn-specgalerainitcontainersecuritycontextwithrunasuser)
        * [`obj spec.galera.initContainer.securityContext.capabilities`](#obj-specgalerainitcontainersecuritycontextcapabilities)
          * [`fn withAdd(add)`](#fn-specgalerainitcontainersecuritycontextcapabilitieswithadd)
          * [`fn withAddMixin(add)`](#fn-specgalerainitcontainersecuritycontextcapabilitieswithaddmixin)
          * [`fn withDrop(drop)`](#fn-specgalerainitcontainersecuritycontextcapabilitieswithdrop)
          * [`fn withDropMixin(drop)`](#fn-specgalerainitcontainersecuritycontextcapabilitieswithdropmixin)
      * [`obj spec.galera.initContainer.startupProbe`](#obj-specgalerainitcontainerstartupprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specgalerainitcontainerstartupprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specgalerainitcontainerstartupprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specgalerainitcontainerstartupprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specgalerainitcontainerstartupprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specgalerainitcontainerstartupprobewithtimeoutseconds)
        * [`obj spec.galera.initContainer.startupProbe.exec`](#obj-specgalerainitcontainerstartupprobeexec)
          * [`fn withCommand(command)`](#fn-specgalerainitcontainerstartupprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specgalerainitcontainerstartupprobeexecwithcommandmixin)
        * [`obj spec.galera.initContainer.startupProbe.httpGet`](#obj-specgalerainitcontainerstartupprobehttpget)
          * [`fn withHost(host)`](#fn-specgalerainitcontainerstartupprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specgalerainitcontainerstartupprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specgalerainitcontainerstartupprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specgalerainitcontainerstartupprobehttpgetwithscheme)
        * [`obj spec.galera.initContainer.startupProbe.tcpSocket`](#obj-specgalerainitcontainerstartupprobetcpsocket)
          * [`fn withHost(host)`](#fn-specgalerainitcontainerstartupprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specgalerainitcontainerstartupprobetcpsocketwithport)
      * [`obj spec.galera.initContainer.volumeMounts`](#obj-specgalerainitcontainervolumemounts)
        * [`fn withMountPath(mountPath)`](#fn-specgalerainitcontainervolumemountswithmountpath)
        * [`fn withName(name)`](#fn-specgalerainitcontainervolumemountswithname)
        * [`fn withReadOnly(readOnly)`](#fn-specgalerainitcontainervolumemountswithreadonly)
        * [`fn withSubPath(subPath)`](#fn-specgalerainitcontainervolumemountswithsubpath)
    * [`obj spec.galera.initJob`](#obj-specgalerainitjob)
      * [`obj spec.galera.initJob.metadata`](#obj-specgalerainitjobmetadata)
        * [`fn withAnnotations(annotations)`](#fn-specgalerainitjobmetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specgalerainitjobmetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specgalerainitjobmetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specgalerainitjobmetadatawithlabelsmixin)
      * [`obj spec.galera.initJob.resources`](#obj-specgalerainitjobresources)
        * [`fn withLimits(limits)`](#fn-specgalerainitjobresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specgalerainitjobresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specgalerainitjobresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specgalerainitjobresourceswithrequestsmixin)
    * [`obj spec.galera.primary`](#obj-specgaleraprimary)
      * [`fn withAutoFailover(autoFailover)`](#fn-specgaleraprimarywithautofailover)
      * [`fn withPodIndex(podIndex)`](#fn-specgaleraprimarywithpodindex)
    * [`obj spec.galera.recovery`](#obj-specgalerarecovery)
      * [`fn withClusterBootstrapTimeout(clusterBootstrapTimeout)`](#fn-specgalerarecoverywithclusterbootstraptimeout)
      * [`fn withClusterDownscaleTimeout(clusterDownscaleTimeout)`](#fn-specgalerarecoverywithclusterdownscaletimeout)
      * [`fn withClusterHealthyTimeout(clusterHealthyTimeout)`](#fn-specgalerarecoverywithclusterhealthytimeout)
      * [`fn withClusterMonitorInterval(clusterMonitorInterval)`](#fn-specgalerarecoverywithclustermonitorinterval)
      * [`fn withClusterUpscaleTimeout(clusterUpscaleTimeout)`](#fn-specgalerarecoverywithclusterupscaletimeout)
      * [`fn withEnabled(enabled)`](#fn-specgalerarecoverywithenabled)
      * [`fn withForceClusterBootstrapInPod(forceClusterBootstrapInPod)`](#fn-specgalerarecoverywithforceclusterbootstrapinpod)
      * [`fn withMinClusterSize(minClusterSize)`](#fn-specgalerarecoverywithminclustersize)
      * [`fn withPodRecoveryTimeout(podRecoveryTimeout)`](#fn-specgalerarecoverywithpodrecoverytimeout)
      * [`fn withPodSyncTimeout(podSyncTimeout)`](#fn-specgalerarecoverywithpodsynctimeout)
      * [`obj spec.galera.recovery.job`](#obj-specgalerarecoveryjob)
        * [`fn withPodAffinity(podAffinity)`](#fn-specgalerarecoveryjobwithpodaffinity)
        * [`obj spec.galera.recovery.job.metadata`](#obj-specgalerarecoveryjobmetadata)
          * [`fn withAnnotations(annotations)`](#fn-specgalerarecoveryjobmetadatawithannotations)
          * [`fn withAnnotationsMixin(annotations)`](#fn-specgalerarecoveryjobmetadatawithannotationsmixin)
          * [`fn withLabels(labels)`](#fn-specgalerarecoveryjobmetadatawithlabels)
          * [`fn withLabelsMixin(labels)`](#fn-specgalerarecoveryjobmetadatawithlabelsmixin)
        * [`obj spec.galera.recovery.job.resources`](#obj-specgalerarecoveryjobresources)
          * [`fn withLimits(limits)`](#fn-specgalerarecoveryjobresourceswithlimits)
          * [`fn withLimitsMixin(limits)`](#fn-specgalerarecoveryjobresourceswithlimitsmixin)
          * [`fn withRequests(requests)`](#fn-specgalerarecoveryjobresourceswithrequests)
          * [`fn withRequestsMixin(requests)`](#fn-specgalerarecoveryjobresourceswithrequestsmixin)
  * [`obj spec.imagePullSecrets`](#obj-specimagepullsecrets)
    * [`fn withName(name)`](#fn-specimagepullsecretswithname)
  * [`obj spec.inheritMetadata`](#obj-specinheritmetadata)
    * [`fn withAnnotations(annotations)`](#fn-specinheritmetadatawithannotations)
    * [`fn withAnnotationsMixin(annotations)`](#fn-specinheritmetadatawithannotationsmixin)
    * [`fn withLabels(labels)`](#fn-specinheritmetadatawithlabels)
    * [`fn withLabelsMixin(labels)`](#fn-specinheritmetadatawithlabelsmixin)
  * [`obj spec.initContainers`](#obj-specinitcontainers)
    * [`fn withArgs(args)`](#fn-specinitcontainerswithargs)
    * [`fn withArgsMixin(args)`](#fn-specinitcontainerswithargsmixin)
    * [`fn withCommand(command)`](#fn-specinitcontainerswithcommand)
    * [`fn withCommandMixin(command)`](#fn-specinitcontainerswithcommandmixin)
    * [`fn withEnv(env)`](#fn-specinitcontainerswithenv)
    * [`fn withEnvMixin(env)`](#fn-specinitcontainerswithenvmixin)
    * [`fn withImage(image)`](#fn-specinitcontainerswithimage)
    * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specinitcontainerswithimagepullpolicy)
    * [`fn withName(name)`](#fn-specinitcontainerswithname)
    * [`fn withVolumeMounts(volumeMounts)`](#fn-specinitcontainerswithvolumemounts)
    * [`fn withVolumeMountsMixin(volumeMounts)`](#fn-specinitcontainerswithvolumemountsmixin)
    * [`obj spec.initContainers.env`](#obj-specinitcontainersenv)
      * [`fn withName(name)`](#fn-specinitcontainersenvwithname)
      * [`fn withValue(value)`](#fn-specinitcontainersenvwithvalue)
      * [`obj spec.initContainers.env.valueFrom`](#obj-specinitcontainersenvvaluefrom)
        * [`obj spec.initContainers.env.valueFrom.configMapKeyRef`](#obj-specinitcontainersenvvaluefromconfigmapkeyref)
          * [`fn withKey(key)`](#fn-specinitcontainersenvvaluefromconfigmapkeyrefwithkey)
          * [`fn withName(name)`](#fn-specinitcontainersenvvaluefromconfigmapkeyrefwithname)
        * [`obj spec.initContainers.env.valueFrom.fieldRef`](#obj-specinitcontainersenvvaluefromfieldref)
          * [`fn withApiVersion(apiVersion)`](#fn-specinitcontainersenvvaluefromfieldrefwithapiversion)
          * [`fn withFieldPath(fieldPath)`](#fn-specinitcontainersenvvaluefromfieldrefwithfieldpath)
        * [`obj spec.initContainers.env.valueFrom.secretKeyRef`](#obj-specinitcontainersenvvaluefromsecretkeyref)
          * [`fn withKey(key)`](#fn-specinitcontainersenvvaluefromsecretkeyrefwithkey)
          * [`fn withName(name)`](#fn-specinitcontainersenvvaluefromsecretkeyrefwithname)
    * [`obj spec.initContainers.resources`](#obj-specinitcontainersresources)
      * [`fn withLimits(limits)`](#fn-specinitcontainersresourceswithlimits)
      * [`fn withLimitsMixin(limits)`](#fn-specinitcontainersresourceswithlimitsmixin)
      * [`fn withRequests(requests)`](#fn-specinitcontainersresourceswithrequests)
      * [`fn withRequestsMixin(requests)`](#fn-specinitcontainersresourceswithrequestsmixin)
    * [`obj spec.initContainers.volumeMounts`](#obj-specinitcontainersvolumemounts)
      * [`fn withMountPath(mountPath)`](#fn-specinitcontainersvolumemountswithmountpath)
      * [`fn withName(name)`](#fn-specinitcontainersvolumemountswithname)
      * [`fn withReadOnly(readOnly)`](#fn-specinitcontainersvolumemountswithreadonly)
      * [`fn withSubPath(subPath)`](#fn-specinitcontainersvolumemountswithsubpath)
  * [`obj spec.livenessProbe`](#obj-speclivenessprobe)
    * [`fn withFailureThreshold(failureThreshold)`](#fn-speclivenessprobewithfailurethreshold)
    * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-speclivenessprobewithinitialdelayseconds)
    * [`fn withPeriodSeconds(periodSeconds)`](#fn-speclivenessprobewithperiodseconds)
    * [`fn withSuccessThreshold(successThreshold)`](#fn-speclivenessprobewithsuccessthreshold)
    * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-speclivenessprobewithtimeoutseconds)
    * [`obj spec.livenessProbe.exec`](#obj-speclivenessprobeexec)
      * [`fn withCommand(command)`](#fn-speclivenessprobeexecwithcommand)
      * [`fn withCommandMixin(command)`](#fn-speclivenessprobeexecwithcommandmixin)
    * [`obj spec.livenessProbe.httpGet`](#obj-speclivenessprobehttpget)
      * [`fn withHost(host)`](#fn-speclivenessprobehttpgetwithhost)
      * [`fn withPath(path)`](#fn-speclivenessprobehttpgetwithpath)
      * [`fn withPort(port)`](#fn-speclivenessprobehttpgetwithport)
      * [`fn withScheme(scheme)`](#fn-speclivenessprobehttpgetwithscheme)
    * [`obj spec.livenessProbe.tcpSocket`](#obj-speclivenessprobetcpsocket)
      * [`fn withHost(host)`](#fn-speclivenessprobetcpsocketwithhost)
      * [`fn withPort(port)`](#fn-speclivenessprobetcpsocketwithport)
  * [`obj spec.maxScale`](#obj-specmaxscale)
    * [`fn withEnabled(enabled)`](#fn-specmaxscalewithenabled)
    * [`fn withImage(image)`](#fn-specmaxscalewithimage)
    * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specmaxscalewithimagepullpolicy)
    * [`fn withReplicas(replicas)`](#fn-specmaxscalewithreplicas)
    * [`fn withRequeueInterval(requeueInterval)`](#fn-specmaxscalewithrequeueinterval)
    * [`fn withServices(services)`](#fn-specmaxscalewithservices)
    * [`fn withServicesMixin(services)`](#fn-specmaxscalewithservicesmixin)
    * [`obj spec.maxScale.admin`](#obj-specmaxscaleadmin)
      * [`fn withGuiEnabled(guiEnabled)`](#fn-specmaxscaleadminwithguienabled)
      * [`fn withPort(port)`](#fn-specmaxscaleadminwithport)
    * [`obj spec.maxScale.auth`](#obj-specmaxscaleauth)
      * [`fn withAdminUsername(adminUsername)`](#fn-specmaxscaleauthwithadminusername)
      * [`fn withClientMaxConnections(clientMaxConnections)`](#fn-specmaxscaleauthwithclientmaxconnections)
      * [`fn withClientUsername(clientUsername)`](#fn-specmaxscaleauthwithclientusername)
      * [`fn withDeleteDefaultAdmin(deleteDefaultAdmin)`](#fn-specmaxscaleauthwithdeletedefaultadmin)
      * [`fn withGenerate(generate)`](#fn-specmaxscaleauthwithgenerate)
      * [`fn withMetricsUsername(metricsUsername)`](#fn-specmaxscaleauthwithmetricsusername)
      * [`fn withMonitorMaxConnections(monitorMaxConnections)`](#fn-specmaxscaleauthwithmonitormaxconnections)
      * [`fn withMonitorUsername(monitorUsername)`](#fn-specmaxscaleauthwithmonitorusername)
      * [`fn withServerMaxConnections(serverMaxConnections)`](#fn-specmaxscaleauthwithservermaxconnections)
      * [`fn withServerUsername(serverUsername)`](#fn-specmaxscaleauthwithserverusername)
      * [`fn withSyncMaxConnections(syncMaxConnections)`](#fn-specmaxscaleauthwithsyncmaxconnections)
      * [`fn withSyncUsername(syncUsername)`](#fn-specmaxscaleauthwithsyncusername)
      * [`obj spec.maxScale.auth.adminPasswordSecretKeyRef`](#obj-specmaxscaleauthadminpasswordsecretkeyref)
        * [`fn withGenerate(generate)`](#fn-specmaxscaleauthadminpasswordsecretkeyrefwithgenerate)
        * [`fn withKey(key)`](#fn-specmaxscaleauthadminpasswordsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specmaxscaleauthadminpasswordsecretkeyrefwithname)
      * [`obj spec.maxScale.auth.clientPasswordSecretKeyRef`](#obj-specmaxscaleauthclientpasswordsecretkeyref)
        * [`fn withGenerate(generate)`](#fn-specmaxscaleauthclientpasswordsecretkeyrefwithgenerate)
        * [`fn withKey(key)`](#fn-specmaxscaleauthclientpasswordsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specmaxscaleauthclientpasswordsecretkeyrefwithname)
      * [`obj spec.maxScale.auth.metricsPasswordSecretKeyRef`](#obj-specmaxscaleauthmetricspasswordsecretkeyref)
        * [`fn withGenerate(generate)`](#fn-specmaxscaleauthmetricspasswordsecretkeyrefwithgenerate)
        * [`fn withKey(key)`](#fn-specmaxscaleauthmetricspasswordsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specmaxscaleauthmetricspasswordsecretkeyrefwithname)
      * [`obj spec.maxScale.auth.monitorPasswordSecretKeyRef`](#obj-specmaxscaleauthmonitorpasswordsecretkeyref)
        * [`fn withGenerate(generate)`](#fn-specmaxscaleauthmonitorpasswordsecretkeyrefwithgenerate)
        * [`fn withKey(key)`](#fn-specmaxscaleauthmonitorpasswordsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specmaxscaleauthmonitorpasswordsecretkeyrefwithname)
      * [`obj spec.maxScale.auth.serverPasswordSecretKeyRef`](#obj-specmaxscaleauthserverpasswordsecretkeyref)
        * [`fn withGenerate(generate)`](#fn-specmaxscaleauthserverpasswordsecretkeyrefwithgenerate)
        * [`fn withKey(key)`](#fn-specmaxscaleauthserverpasswordsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specmaxscaleauthserverpasswordsecretkeyrefwithname)
      * [`obj spec.maxScale.auth.syncPasswordSecretKeyRef`](#obj-specmaxscaleauthsyncpasswordsecretkeyref)
        * [`fn withGenerate(generate)`](#fn-specmaxscaleauthsyncpasswordsecretkeyrefwithgenerate)
        * [`fn withKey(key)`](#fn-specmaxscaleauthsyncpasswordsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specmaxscaleauthsyncpasswordsecretkeyrefwithname)
    * [`obj spec.maxScale.config`](#obj-specmaxscaleconfig)
      * [`fn withParams(params)`](#fn-specmaxscaleconfigwithparams)
      * [`fn withParamsMixin(params)`](#fn-specmaxscaleconfigwithparamsmixin)
      * [`obj spec.maxScale.config.sync`](#obj-specmaxscaleconfigsync)
        * [`fn withDatabase(database)`](#fn-specmaxscaleconfigsyncwithdatabase)
        * [`fn withInterval(interval)`](#fn-specmaxscaleconfigsyncwithinterval)
        * [`fn withTimeout(timeout)`](#fn-specmaxscaleconfigsyncwithtimeout)
      * [`obj spec.maxScale.config.volumeClaimTemplate`](#obj-specmaxscaleconfigvolumeclaimtemplate)
        * [`fn withAccessModes(accessModes)`](#fn-specmaxscaleconfigvolumeclaimtemplatewithaccessmodes)
        * [`fn withAccessModesMixin(accessModes)`](#fn-specmaxscaleconfigvolumeclaimtemplatewithaccessmodesmixin)
        * [`fn withStorageClassName(storageClassName)`](#fn-specmaxscaleconfigvolumeclaimtemplatewithstorageclassname)
        * [`obj spec.maxScale.config.volumeClaimTemplate.metadata`](#obj-specmaxscaleconfigvolumeclaimtemplatemetadata)
          * [`fn withAnnotations(annotations)`](#fn-specmaxscaleconfigvolumeclaimtemplatemetadatawithannotations)
          * [`fn withAnnotationsMixin(annotations)`](#fn-specmaxscaleconfigvolumeclaimtemplatemetadatawithannotationsmixin)
          * [`fn withLabels(labels)`](#fn-specmaxscaleconfigvolumeclaimtemplatemetadatawithlabels)
          * [`fn withLabelsMixin(labels)`](#fn-specmaxscaleconfigvolumeclaimtemplatemetadatawithlabelsmixin)
        * [`obj spec.maxScale.config.volumeClaimTemplate.resources`](#obj-specmaxscaleconfigvolumeclaimtemplateresources)
          * [`fn withLimits(limits)`](#fn-specmaxscaleconfigvolumeclaimtemplateresourceswithlimits)
          * [`fn withLimitsMixin(limits)`](#fn-specmaxscaleconfigvolumeclaimtemplateresourceswithlimitsmixin)
          * [`fn withRequests(requests)`](#fn-specmaxscaleconfigvolumeclaimtemplateresourceswithrequests)
          * [`fn withRequestsMixin(requests)`](#fn-specmaxscaleconfigvolumeclaimtemplateresourceswithrequestsmixin)
        * [`obj spec.maxScale.config.volumeClaimTemplate.selector`](#obj-specmaxscaleconfigvolumeclaimtemplateselector)
          * [`fn withMatchExpressions(matchExpressions)`](#fn-specmaxscaleconfigvolumeclaimtemplateselectorwithmatchexpressions)
          * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specmaxscaleconfigvolumeclaimtemplateselectorwithmatchexpressionsmixin)
          * [`fn withMatchLabels(matchLabels)`](#fn-specmaxscaleconfigvolumeclaimtemplateselectorwithmatchlabels)
          * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specmaxscaleconfigvolumeclaimtemplateselectorwithmatchlabelsmixin)
          * [`obj spec.maxScale.config.volumeClaimTemplate.selector.matchExpressions`](#obj-specmaxscaleconfigvolumeclaimtemplateselectormatchexpressions)
            * [`fn withKey(key)`](#fn-specmaxscaleconfigvolumeclaimtemplateselectormatchexpressionswithkey)
            * [`fn withOperator(operator)`](#fn-specmaxscaleconfigvolumeclaimtemplateselectormatchexpressionswithoperator)
            * [`fn withValues(values)`](#fn-specmaxscaleconfigvolumeclaimtemplateselectormatchexpressionswithvalues)
            * [`fn withValuesMixin(values)`](#fn-specmaxscaleconfigvolumeclaimtemplateselectormatchexpressionswithvaluesmixin)
    * [`obj spec.maxScale.connection`](#obj-specmaxscaleconnection)
      * [`fn withParams(params)`](#fn-specmaxscaleconnectionwithparams)
      * [`fn withParamsMixin(params)`](#fn-specmaxscaleconnectionwithparamsmixin)
      * [`fn withPort(port)`](#fn-specmaxscaleconnectionwithport)
      * [`fn withSecretName(secretName)`](#fn-specmaxscaleconnectionwithsecretname)
      * [`fn withServiceName(serviceName)`](#fn-specmaxscaleconnectionwithservicename)
      * [`obj spec.maxScale.connection.healthCheck`](#obj-specmaxscaleconnectionhealthcheck)
        * [`fn withInterval(interval)`](#fn-specmaxscaleconnectionhealthcheckwithinterval)
        * [`fn withRetryInterval(retryInterval)`](#fn-specmaxscaleconnectionhealthcheckwithretryinterval)
      * [`obj spec.maxScale.connection.secretTemplate`](#obj-specmaxscaleconnectionsecrettemplate)
        * [`fn withDatabaseKey(databaseKey)`](#fn-specmaxscaleconnectionsecrettemplatewithdatabasekey)
        * [`fn withFormat(format)`](#fn-specmaxscaleconnectionsecrettemplatewithformat)
        * [`fn withHostKey(hostKey)`](#fn-specmaxscaleconnectionsecrettemplatewithhostkey)
        * [`fn withKey(key)`](#fn-specmaxscaleconnectionsecrettemplatewithkey)
        * [`fn withPasswordKey(passwordKey)`](#fn-specmaxscaleconnectionsecrettemplatewithpasswordkey)
        * [`fn withPortKey(portKey)`](#fn-specmaxscaleconnectionsecrettemplatewithportkey)
        * [`fn withUsernameKey(usernameKey)`](#fn-specmaxscaleconnectionsecrettemplatewithusernamekey)
        * [`obj spec.maxScale.connection.secretTemplate.metadata`](#obj-specmaxscaleconnectionsecrettemplatemetadata)
          * [`fn withAnnotations(annotations)`](#fn-specmaxscaleconnectionsecrettemplatemetadatawithannotations)
          * [`fn withAnnotationsMixin(annotations)`](#fn-specmaxscaleconnectionsecrettemplatemetadatawithannotationsmixin)
          * [`fn withLabels(labels)`](#fn-specmaxscaleconnectionsecrettemplatemetadatawithlabels)
          * [`fn withLabelsMixin(labels)`](#fn-specmaxscaleconnectionsecrettemplatemetadatawithlabelsmixin)
    * [`obj spec.maxScale.guiKubernetesService`](#obj-specmaxscaleguikubernetesservice)
      * [`fn withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)`](#fn-specmaxscaleguikubernetesservicewithallocateloadbalancernodeports)
      * [`fn withExternalTrafficPolicy(externalTrafficPolicy)`](#fn-specmaxscaleguikubernetesservicewithexternaltrafficpolicy)
      * [`fn withLoadBalancerIP(loadBalancerIP)`](#fn-specmaxscaleguikubernetesservicewithloadbalancerip)
      * [`fn withLoadBalancerSourceRanges(loadBalancerSourceRanges)`](#fn-specmaxscaleguikubernetesservicewithloadbalancersourceranges)
      * [`fn withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)`](#fn-specmaxscaleguikubernetesservicewithloadbalancersourcerangesmixin)
      * [`fn withSessionAffinity(sessionAffinity)`](#fn-specmaxscaleguikubernetesservicewithsessionaffinity)
      * [`fn withType(type)`](#fn-specmaxscaleguikubernetesservicewithtype)
      * [`obj spec.maxScale.guiKubernetesService.metadata`](#obj-specmaxscaleguikubernetesservicemetadata)
        * [`fn withAnnotations(annotations)`](#fn-specmaxscaleguikubernetesservicemetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specmaxscaleguikubernetesservicemetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specmaxscaleguikubernetesservicemetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specmaxscaleguikubernetesservicemetadatawithlabelsmixin)
    * [`obj spec.maxScale.kubernetesService`](#obj-specmaxscalekubernetesservice)
      * [`fn withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)`](#fn-specmaxscalekubernetesservicewithallocateloadbalancernodeports)
      * [`fn withExternalTrafficPolicy(externalTrafficPolicy)`](#fn-specmaxscalekubernetesservicewithexternaltrafficpolicy)
      * [`fn withLoadBalancerIP(loadBalancerIP)`](#fn-specmaxscalekubernetesservicewithloadbalancerip)
      * [`fn withLoadBalancerSourceRanges(loadBalancerSourceRanges)`](#fn-specmaxscalekubernetesservicewithloadbalancersourceranges)
      * [`fn withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)`](#fn-specmaxscalekubernetesservicewithloadbalancersourcerangesmixin)
      * [`fn withSessionAffinity(sessionAffinity)`](#fn-specmaxscalekubernetesservicewithsessionaffinity)
      * [`fn withType(type)`](#fn-specmaxscalekubernetesservicewithtype)
      * [`obj spec.maxScale.kubernetesService.metadata`](#obj-specmaxscalekubernetesservicemetadata)
        * [`fn withAnnotations(annotations)`](#fn-specmaxscalekubernetesservicemetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specmaxscalekubernetesservicemetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specmaxscalekubernetesservicemetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specmaxscalekubernetesservicemetadatawithlabelsmixin)
    * [`obj spec.maxScale.metrics`](#obj-specmaxscalemetrics)
      * [`fn withEnabled(enabled)`](#fn-specmaxscalemetricswithenabled)
      * [`obj spec.maxScale.metrics.exporter`](#obj-specmaxscalemetricsexporter)
        * [`fn withArgs(args)`](#fn-specmaxscalemetricsexporterwithargs)
        * [`fn withArgsMixin(args)`](#fn-specmaxscalemetricsexporterwithargsmixin)
        * [`fn withImage(image)`](#fn-specmaxscalemetricsexporterwithimage)
        * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specmaxscalemetricsexporterwithimagepullpolicy)
        * [`fn withImagePullSecrets(imagePullSecrets)`](#fn-specmaxscalemetricsexporterwithimagepullsecrets)
        * [`fn withImagePullSecretsMixin(imagePullSecrets)`](#fn-specmaxscalemetricsexporterwithimagepullsecretsmixin)
        * [`fn withNodeSelector(nodeSelector)`](#fn-specmaxscalemetricsexporterwithnodeselector)
        * [`fn withNodeSelectorMixin(nodeSelector)`](#fn-specmaxscalemetricsexporterwithnodeselectormixin)
        * [`fn withPort(port)`](#fn-specmaxscalemetricsexporterwithport)
        * [`fn withPriorityClassName(priorityClassName)`](#fn-specmaxscalemetricsexporterwithpriorityclassname)
        * [`fn withTolerations(tolerations)`](#fn-specmaxscalemetricsexporterwithtolerations)
        * [`fn withTolerationsMixin(tolerations)`](#fn-specmaxscalemetricsexporterwithtolerationsmixin)
        * [`obj spec.maxScale.metrics.exporter.affinity`](#obj-specmaxscalemetricsexporteraffinity)
          * [`fn withAntiAffinityEnabled(antiAffinityEnabled)`](#fn-specmaxscalemetricsexporteraffinitywithantiaffinityenabled)
          * [`obj spec.maxScale.metrics.exporter.affinity.nodeAffinity`](#obj-specmaxscalemetricsexporteraffinitynodeaffinity)
            * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitywithpreferredduringschedulingignoredduringexecution)
            * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
            * [`obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecution)
              * [`fn withWeight(weight)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionwithweight)
              * [`obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference`](#obj-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreference)
                * [`fn withMatchExpressions(matchExpressions)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressions)
                * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressionsmixin)
                * [`fn withMatchFields(matchFields)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfields)
                * [`fn withMatchFieldsMixin(matchFields)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfieldsmixin)
                * [`obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions`](#obj-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressions)
                  * [`fn withKey(key)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithkey)
                  * [`fn withOperator(operator)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithoperator)
                  * [`fn withValues(values)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvalues)
                  * [`fn withValuesMixin(values)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvaluesmixin)
                * [`obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields`](#obj-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfields)
                  * [`fn withKey(key)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithkey)
                  * [`fn withOperator(operator)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithoperator)
                  * [`fn withValues(values)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvalues)
                  * [`fn withValuesMixin(values)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvaluesmixin)
            * [`obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecution)
              * [`fn withNodeSelectorTerms(nodeSelectorTerms)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectorterms)
              * [`fn withNodeSelectorTermsMixin(nodeSelectorTerms)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectortermsmixin)
              * [`obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms`](#obj-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectorterms)
                * [`fn withMatchExpressions(matchExpressions)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressions)
                * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressionsmixin)
                * [`fn withMatchFields(matchFields)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfields)
                * [`fn withMatchFieldsMixin(matchFields)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfieldsmixin)
                * [`obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions`](#obj-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressions)
                  * [`fn withKey(key)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithkey)
                  * [`fn withOperator(operator)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithoperator)
                  * [`fn withValues(values)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvalues)
                  * [`fn withValuesMixin(values)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvaluesmixin)
                * [`obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields`](#obj-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfields)
                  * [`fn withKey(key)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithkey)
                  * [`fn withOperator(operator)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithoperator)
                  * [`fn withValues(values)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvalues)
                  * [`fn withValuesMixin(values)`](#fn-specmaxscalemetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvaluesmixin)
          * [`obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity`](#obj-specmaxscalemetricsexporteraffinitypodantiaffinity)
            * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecution)
            * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
            * [`fn withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecution)
            * [`fn withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecutionmixin)
            * [`obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecution)
              * [`fn withWeight(weight)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionwithweight)
              * [`obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm`](#obj-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinityterm)
                * [`fn withTopologyKey(topologyKey)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermwithtopologykey)
                * [`obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector`](#obj-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselector)
                  * [`fn withMatchExpressions(matchExpressions)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressions)
                  * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressionsmixin)
                  * [`fn withMatchLabels(matchLabels)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabels)
                  * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabelsmixin)
                  * [`obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions`](#obj-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressions)
                    * [`fn withKey(key)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithkey)
                    * [`fn withOperator(operator)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithoperator)
                    * [`fn withValues(values)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvalues)
                    * [`fn withValuesMixin(values)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvaluesmixin)
            * [`obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecution)
              * [`fn withTopologyKey(topologyKey)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionwithtopologykey)
              * [`obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector`](#obj-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselector)
                * [`fn withMatchExpressions(matchExpressions)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressions)
                * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressionsmixin)
                * [`fn withMatchLabels(matchLabels)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabels)
                * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabelsmixin)
                * [`obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions`](#obj-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressions)
                  * [`fn withKey(key)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithkey)
                  * [`fn withOperator(operator)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithoperator)
                  * [`fn withValues(values)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvalues)
                  * [`fn withValuesMixin(values)`](#fn-specmaxscalemetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvaluesmixin)
        * [`obj spec.maxScale.metrics.exporter.imagePullSecrets`](#obj-specmaxscalemetricsexporterimagepullsecrets)
          * [`fn withName(name)`](#fn-specmaxscalemetricsexporterimagepullsecretswithname)
        * [`obj spec.maxScale.metrics.exporter.podMetadata`](#obj-specmaxscalemetricsexporterpodmetadata)
          * [`fn withAnnotations(annotations)`](#fn-specmaxscalemetricsexporterpodmetadatawithannotations)
          * [`fn withAnnotationsMixin(annotations)`](#fn-specmaxscalemetricsexporterpodmetadatawithannotationsmixin)
          * [`fn withLabels(labels)`](#fn-specmaxscalemetricsexporterpodmetadatawithlabels)
          * [`fn withLabelsMixin(labels)`](#fn-specmaxscalemetricsexporterpodmetadatawithlabelsmixin)
        * [`obj spec.maxScale.metrics.exporter.podSecurityContext`](#obj-specmaxscalemetricsexporterpodsecuritycontext)
          * [`fn withFsGroup(fsGroup)`](#fn-specmaxscalemetricsexporterpodsecuritycontextwithfsgroup)
          * [`fn withFsGroupChangePolicy(fsGroupChangePolicy)`](#fn-specmaxscalemetricsexporterpodsecuritycontextwithfsgroupchangepolicy)
          * [`fn withRunAsGroup(runAsGroup)`](#fn-specmaxscalemetricsexporterpodsecuritycontextwithrunasgroup)
          * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specmaxscalemetricsexporterpodsecuritycontextwithrunasnonroot)
          * [`fn withRunAsUser(runAsUser)`](#fn-specmaxscalemetricsexporterpodsecuritycontextwithrunasuser)
          * [`fn withSupplementalGroups(supplementalGroups)`](#fn-specmaxscalemetricsexporterpodsecuritycontextwithsupplementalgroups)
          * [`fn withSupplementalGroupsMixin(supplementalGroups)`](#fn-specmaxscalemetricsexporterpodsecuritycontextwithsupplementalgroupsmixin)
          * [`obj spec.maxScale.metrics.exporter.podSecurityContext.appArmorProfile`](#obj-specmaxscalemetricsexporterpodsecuritycontextapparmorprofile)
            * [`fn withLocalhostProfile(localhostProfile)`](#fn-specmaxscalemetricsexporterpodsecuritycontextapparmorprofilewithlocalhostprofile)
            * [`fn withType(type)`](#fn-specmaxscalemetricsexporterpodsecuritycontextapparmorprofilewithtype)
          * [`obj spec.maxScale.metrics.exporter.podSecurityContext.seLinuxOptions`](#obj-specmaxscalemetricsexporterpodsecuritycontextselinuxoptions)
            * [`fn withLevel(level)`](#fn-specmaxscalemetricsexporterpodsecuritycontextselinuxoptionswithlevel)
            * [`fn withRole(role)`](#fn-specmaxscalemetricsexporterpodsecuritycontextselinuxoptionswithrole)
            * [`fn withType(type)`](#fn-specmaxscalemetricsexporterpodsecuritycontextselinuxoptionswithtype)
            * [`fn withUser(user)`](#fn-specmaxscalemetricsexporterpodsecuritycontextselinuxoptionswithuser)
          * [`obj spec.maxScale.metrics.exporter.podSecurityContext.seccompProfile`](#obj-specmaxscalemetricsexporterpodsecuritycontextseccompprofile)
            * [`fn withLocalhostProfile(localhostProfile)`](#fn-specmaxscalemetricsexporterpodsecuritycontextseccompprofilewithlocalhostprofile)
            * [`fn withType(type)`](#fn-specmaxscalemetricsexporterpodsecuritycontextseccompprofilewithtype)
        * [`obj spec.maxScale.metrics.exporter.resources`](#obj-specmaxscalemetricsexporterresources)
          * [`fn withLimits(limits)`](#fn-specmaxscalemetricsexporterresourceswithlimits)
          * [`fn withLimitsMixin(limits)`](#fn-specmaxscalemetricsexporterresourceswithlimitsmixin)
          * [`fn withRequests(requests)`](#fn-specmaxscalemetricsexporterresourceswithrequests)
          * [`fn withRequestsMixin(requests)`](#fn-specmaxscalemetricsexporterresourceswithrequestsmixin)
        * [`obj spec.maxScale.metrics.exporter.securityContext`](#obj-specmaxscalemetricsexportersecuritycontext)
          * [`fn withAllowPrivilegeEscalation(allowPrivilegeEscalation)`](#fn-specmaxscalemetricsexportersecuritycontextwithallowprivilegeescalation)
          * [`fn withPrivileged(privileged)`](#fn-specmaxscalemetricsexportersecuritycontextwithprivileged)
          * [`fn withReadOnlyRootFilesystem(readOnlyRootFilesystem)`](#fn-specmaxscalemetricsexportersecuritycontextwithreadonlyrootfilesystem)
          * [`fn withRunAsGroup(runAsGroup)`](#fn-specmaxscalemetricsexportersecuritycontextwithrunasgroup)
          * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specmaxscalemetricsexportersecuritycontextwithrunasnonroot)
          * [`fn withRunAsUser(runAsUser)`](#fn-specmaxscalemetricsexportersecuritycontextwithrunasuser)
          * [`obj spec.maxScale.metrics.exporter.securityContext.capabilities`](#obj-specmaxscalemetricsexportersecuritycontextcapabilities)
            * [`fn withAdd(add)`](#fn-specmaxscalemetricsexportersecuritycontextcapabilitieswithadd)
            * [`fn withAddMixin(add)`](#fn-specmaxscalemetricsexportersecuritycontextcapabilitieswithaddmixin)
            * [`fn withDrop(drop)`](#fn-specmaxscalemetricsexportersecuritycontextcapabilitieswithdrop)
            * [`fn withDropMixin(drop)`](#fn-specmaxscalemetricsexportersecuritycontextcapabilitieswithdropmixin)
        * [`obj spec.maxScale.metrics.exporter.tolerations`](#obj-specmaxscalemetricsexportertolerations)
          * [`fn withEffect(effect)`](#fn-specmaxscalemetricsexportertolerationswitheffect)
          * [`fn withKey(key)`](#fn-specmaxscalemetricsexportertolerationswithkey)
          * [`fn withOperator(operator)`](#fn-specmaxscalemetricsexportertolerationswithoperator)
          * [`fn withTolerationSeconds(tolerationSeconds)`](#fn-specmaxscalemetricsexportertolerationswithtolerationseconds)
          * [`fn withValue(value)`](#fn-specmaxscalemetricsexportertolerationswithvalue)
      * [`obj spec.maxScale.metrics.serviceMonitor`](#obj-specmaxscalemetricsservicemonitor)
        * [`fn withInterval(interval)`](#fn-specmaxscalemetricsservicemonitorwithinterval)
        * [`fn withJobLabel(jobLabel)`](#fn-specmaxscalemetricsservicemonitorwithjoblabel)
        * [`fn withPrometheusRelease(prometheusRelease)`](#fn-specmaxscalemetricsservicemonitorwithprometheusrelease)
        * [`fn withScrapeTimeout(scrapeTimeout)`](#fn-specmaxscalemetricsservicemonitorwithscrapetimeout)
    * [`obj spec.maxScale.monitor`](#obj-specmaxscalemonitor)
      * [`fn withCooperativeMonitoring(cooperativeMonitoring)`](#fn-specmaxscalemonitorwithcooperativemonitoring)
      * [`fn withInterval(interval)`](#fn-specmaxscalemonitorwithinterval)
      * [`fn withModule(module)`](#fn-specmaxscalemonitorwithmodule)
      * [`fn withName(name)`](#fn-specmaxscalemonitorwithname)
      * [`fn withParams(params)`](#fn-specmaxscalemonitorwithparams)
      * [`fn withParamsMixin(params)`](#fn-specmaxscalemonitorwithparamsmixin)
      * [`fn withSuspend(suspend)`](#fn-specmaxscalemonitorwithsuspend)
    * [`obj spec.maxScale.podDisruptionBudget`](#obj-specmaxscalepoddisruptionbudget)
      * [`fn withMaxUnavailable(maxUnavailable)`](#fn-specmaxscalepoddisruptionbudgetwithmaxunavailable)
      * [`fn withMinAvailable(minAvailable)`](#fn-specmaxscalepoddisruptionbudgetwithminavailable)
    * [`obj spec.maxScale.services`](#obj-specmaxscaleservices)
      * [`fn withName(name)`](#fn-specmaxscaleserviceswithname)
      * [`fn withParams(params)`](#fn-specmaxscaleserviceswithparams)
      * [`fn withParamsMixin(params)`](#fn-specmaxscaleserviceswithparamsmixin)
      * [`fn withRouter(router)`](#fn-specmaxscaleserviceswithrouter)
      * [`fn withSuspend(suspend)`](#fn-specmaxscaleserviceswithsuspend)
      * [`obj spec.maxScale.services.listener`](#obj-specmaxscaleserviceslistener)
        * [`fn withName(name)`](#fn-specmaxscaleserviceslistenerwithname)
        * [`fn withParams(params)`](#fn-specmaxscaleserviceslistenerwithparams)
        * [`fn withParamsMixin(params)`](#fn-specmaxscaleserviceslistenerwithparamsmixin)
        * [`fn withPort(port)`](#fn-specmaxscaleserviceslistenerwithport)
        * [`fn withProtocol(protocol)`](#fn-specmaxscaleserviceslistenerwithprotocol)
        * [`fn withSuspend(suspend)`](#fn-specmaxscaleserviceslistenerwithsuspend)
    * [`obj spec.maxScale.tls`](#obj-specmaxscaletls)
      * [`fn withEnabled(enabled)`](#fn-specmaxscaletlswithenabled)
      * [`fn withReplicationSSLEnabled(replicationSSLEnabled)`](#fn-specmaxscaletlswithreplicationsslenabled)
      * [`fn withVerifyPeerCertificate(verifyPeerCertificate)`](#fn-specmaxscaletlswithverifypeercertificate)
      * [`fn withVerifyPeerHost(verifyPeerHost)`](#fn-specmaxscaletlswithverifypeerhost)
      * [`obj spec.maxScale.tls.adminCASecretRef`](#obj-specmaxscaletlsadmincasecretref)
        * [`fn withName(name)`](#fn-specmaxscaletlsadmincasecretrefwithname)
      * [`obj spec.maxScale.tls.adminCertIssuerRef`](#obj-specmaxscaletlsadmincertissuerref)
        * [`fn withGroup(group)`](#fn-specmaxscaletlsadmincertissuerrefwithgroup)
        * [`fn withKind(kind)`](#fn-specmaxscaletlsadmincertissuerrefwithkind)
        * [`fn withName(name)`](#fn-specmaxscaletlsadmincertissuerrefwithname)
      * [`obj spec.maxScale.tls.adminCertSecretRef`](#obj-specmaxscaletlsadmincertsecretref)
        * [`fn withName(name)`](#fn-specmaxscaletlsadmincertsecretrefwithname)
      * [`obj spec.maxScale.tls.listenerCASecretRef`](#obj-specmaxscaletlslistenercasecretref)
        * [`fn withName(name)`](#fn-specmaxscaletlslistenercasecretrefwithname)
      * [`obj spec.maxScale.tls.listenerCertIssuerRef`](#obj-specmaxscaletlslistenercertissuerref)
        * [`fn withGroup(group)`](#fn-specmaxscaletlslistenercertissuerrefwithgroup)
        * [`fn withKind(kind)`](#fn-specmaxscaletlslistenercertissuerrefwithkind)
        * [`fn withName(name)`](#fn-specmaxscaletlslistenercertissuerrefwithname)
      * [`obj spec.maxScale.tls.listenerCertSecretRef`](#obj-specmaxscaletlslistenercertsecretref)
        * [`fn withName(name)`](#fn-specmaxscaletlslistenercertsecretrefwithname)
      * [`obj spec.maxScale.tls.serverCASecretRef`](#obj-specmaxscaletlsservercasecretref)
        * [`fn withName(name)`](#fn-specmaxscaletlsservercasecretrefwithname)
      * [`obj spec.maxScale.tls.serverCertSecretRef`](#obj-specmaxscaletlsservercertsecretref)
        * [`fn withName(name)`](#fn-specmaxscaletlsservercertsecretrefwithname)
    * [`obj spec.maxScale.updateStrategy`](#obj-specmaxscaleupdatestrategy)
      * [`fn withType(type)`](#fn-specmaxscaleupdatestrategywithtype)
      * [`obj spec.maxScale.updateStrategy.rollingUpdate`](#obj-specmaxscaleupdatestrategyrollingupdate)
        * [`fn withMaxUnavailable(maxUnavailable)`](#fn-specmaxscaleupdatestrategyrollingupdatewithmaxunavailable)
        * [`fn withPartition(partition)`](#fn-specmaxscaleupdatestrategyrollingupdatewithpartition)
  * [`obj spec.maxScaleRef`](#obj-specmaxscaleref)
    * [`fn withName(name)`](#fn-specmaxscalerefwithname)
    * [`fn withNamespace(namespace)`](#fn-specmaxscalerefwithnamespace)
  * [`obj spec.metrics`](#obj-specmetrics)
    * [`fn withEnabled(enabled)`](#fn-specmetricswithenabled)
    * [`fn withUsername(username)`](#fn-specmetricswithusername)
    * [`obj spec.metrics.exporter`](#obj-specmetricsexporter)
      * [`fn withArgs(args)`](#fn-specmetricsexporterwithargs)
      * [`fn withArgsMixin(args)`](#fn-specmetricsexporterwithargsmixin)
      * [`fn withImage(image)`](#fn-specmetricsexporterwithimage)
      * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specmetricsexporterwithimagepullpolicy)
      * [`fn withImagePullSecrets(imagePullSecrets)`](#fn-specmetricsexporterwithimagepullsecrets)
      * [`fn withImagePullSecretsMixin(imagePullSecrets)`](#fn-specmetricsexporterwithimagepullsecretsmixin)
      * [`fn withNodeSelector(nodeSelector)`](#fn-specmetricsexporterwithnodeselector)
      * [`fn withNodeSelectorMixin(nodeSelector)`](#fn-specmetricsexporterwithnodeselectormixin)
      * [`fn withPort(port)`](#fn-specmetricsexporterwithport)
      * [`fn withPriorityClassName(priorityClassName)`](#fn-specmetricsexporterwithpriorityclassname)
      * [`fn withTolerations(tolerations)`](#fn-specmetricsexporterwithtolerations)
      * [`fn withTolerationsMixin(tolerations)`](#fn-specmetricsexporterwithtolerationsmixin)
      * [`obj spec.metrics.exporter.affinity`](#obj-specmetricsexporteraffinity)
        * [`fn withAntiAffinityEnabled(antiAffinityEnabled)`](#fn-specmetricsexporteraffinitywithantiaffinityenabled)
        * [`obj spec.metrics.exporter.affinity.nodeAffinity`](#obj-specmetricsexporteraffinitynodeaffinity)
          * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specmetricsexporteraffinitynodeaffinitywithpreferredduringschedulingignoredduringexecution)
          * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specmetricsexporteraffinitynodeaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
          * [`obj spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecution)
            * [`fn withWeight(weight)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionwithweight)
            * [`obj spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference`](#obj-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreference)
              * [`fn withMatchExpressions(matchExpressions)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressions)
              * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressionsmixin)
              * [`fn withMatchFields(matchFields)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfields)
              * [`fn withMatchFieldsMixin(matchFields)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfieldsmixin)
              * [`obj spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions`](#obj-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressions)
                * [`fn withKey(key)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithkey)
                * [`fn withOperator(operator)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithoperator)
                * [`fn withValues(values)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvaluesmixin)
              * [`obj spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields`](#obj-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfields)
                * [`fn withKey(key)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithkey)
                * [`fn withOperator(operator)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithoperator)
                * [`fn withValues(values)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specmetricsexporteraffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvaluesmixin)
          * [`obj spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecution)
            * [`fn withNodeSelectorTerms(nodeSelectorTerms)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectorterms)
            * [`fn withNodeSelectorTermsMixin(nodeSelectorTerms)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectortermsmixin)
            * [`obj spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms`](#obj-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectorterms)
              * [`fn withMatchExpressions(matchExpressions)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressions)
              * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressionsmixin)
              * [`fn withMatchFields(matchFields)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfields)
              * [`fn withMatchFieldsMixin(matchFields)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfieldsmixin)
              * [`obj spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions`](#obj-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressions)
                * [`fn withKey(key)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithkey)
                * [`fn withOperator(operator)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithoperator)
                * [`fn withValues(values)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvaluesmixin)
              * [`obj spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields`](#obj-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfields)
                * [`fn withKey(key)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithkey)
                * [`fn withOperator(operator)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithoperator)
                * [`fn withValues(values)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specmetricsexporteraffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvaluesmixin)
        * [`obj spec.metrics.exporter.affinity.podAntiAffinity`](#obj-specmetricsexporteraffinitypodantiaffinity)
          * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specmetricsexporteraffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecution)
          * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specmetricsexporteraffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
          * [`fn withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specmetricsexporteraffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecution)
          * [`fn withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specmetricsexporteraffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecutionmixin)
          * [`obj spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecution)
            * [`fn withWeight(weight)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionwithweight)
            * [`obj spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm`](#obj-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinityterm)
              * [`fn withTopologyKey(topologyKey)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermwithtopologykey)
              * [`obj spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector`](#obj-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselector)
                * [`fn withMatchExpressions(matchExpressions)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressions)
                * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressionsmixin)
                * [`fn withMatchLabels(matchLabels)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabels)
                * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabelsmixin)
                * [`obj spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions`](#obj-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressions)
                  * [`fn withKey(key)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithkey)
                  * [`fn withOperator(operator)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithoperator)
                  * [`fn withValues(values)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvalues)
                  * [`fn withValuesMixin(values)`](#fn-specmetricsexporteraffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvaluesmixin)
          * [`obj spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecution)
            * [`fn withTopologyKey(topologyKey)`](#fn-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionwithtopologykey)
            * [`obj spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector`](#obj-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselector)
              * [`fn withMatchExpressions(matchExpressions)`](#fn-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressions)
              * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressionsmixin)
              * [`fn withMatchLabels(matchLabels)`](#fn-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabels)
              * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabelsmixin)
              * [`obj spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions`](#obj-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressions)
                * [`fn withKey(key)`](#fn-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithkey)
                * [`fn withOperator(operator)`](#fn-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithoperator)
                * [`fn withValues(values)`](#fn-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvalues)
                * [`fn withValuesMixin(values)`](#fn-specmetricsexporteraffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvaluesmixin)
      * [`obj spec.metrics.exporter.imagePullSecrets`](#obj-specmetricsexporterimagepullsecrets)
        * [`fn withName(name)`](#fn-specmetricsexporterimagepullsecretswithname)
      * [`obj spec.metrics.exporter.podMetadata`](#obj-specmetricsexporterpodmetadata)
        * [`fn withAnnotations(annotations)`](#fn-specmetricsexporterpodmetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specmetricsexporterpodmetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specmetricsexporterpodmetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specmetricsexporterpodmetadatawithlabelsmixin)
      * [`obj spec.metrics.exporter.podSecurityContext`](#obj-specmetricsexporterpodsecuritycontext)
        * [`fn withFsGroup(fsGroup)`](#fn-specmetricsexporterpodsecuritycontextwithfsgroup)
        * [`fn withFsGroupChangePolicy(fsGroupChangePolicy)`](#fn-specmetricsexporterpodsecuritycontextwithfsgroupchangepolicy)
        * [`fn withRunAsGroup(runAsGroup)`](#fn-specmetricsexporterpodsecuritycontextwithrunasgroup)
        * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specmetricsexporterpodsecuritycontextwithrunasnonroot)
        * [`fn withRunAsUser(runAsUser)`](#fn-specmetricsexporterpodsecuritycontextwithrunasuser)
        * [`fn withSupplementalGroups(supplementalGroups)`](#fn-specmetricsexporterpodsecuritycontextwithsupplementalgroups)
        * [`fn withSupplementalGroupsMixin(supplementalGroups)`](#fn-specmetricsexporterpodsecuritycontextwithsupplementalgroupsmixin)
        * [`obj spec.metrics.exporter.podSecurityContext.appArmorProfile`](#obj-specmetricsexporterpodsecuritycontextapparmorprofile)
          * [`fn withLocalhostProfile(localhostProfile)`](#fn-specmetricsexporterpodsecuritycontextapparmorprofilewithlocalhostprofile)
          * [`fn withType(type)`](#fn-specmetricsexporterpodsecuritycontextapparmorprofilewithtype)
        * [`obj spec.metrics.exporter.podSecurityContext.seLinuxOptions`](#obj-specmetricsexporterpodsecuritycontextselinuxoptions)
          * [`fn withLevel(level)`](#fn-specmetricsexporterpodsecuritycontextselinuxoptionswithlevel)
          * [`fn withRole(role)`](#fn-specmetricsexporterpodsecuritycontextselinuxoptionswithrole)
          * [`fn withType(type)`](#fn-specmetricsexporterpodsecuritycontextselinuxoptionswithtype)
          * [`fn withUser(user)`](#fn-specmetricsexporterpodsecuritycontextselinuxoptionswithuser)
        * [`obj spec.metrics.exporter.podSecurityContext.seccompProfile`](#obj-specmetricsexporterpodsecuritycontextseccompprofile)
          * [`fn withLocalhostProfile(localhostProfile)`](#fn-specmetricsexporterpodsecuritycontextseccompprofilewithlocalhostprofile)
          * [`fn withType(type)`](#fn-specmetricsexporterpodsecuritycontextseccompprofilewithtype)
      * [`obj spec.metrics.exporter.resources`](#obj-specmetricsexporterresources)
        * [`fn withLimits(limits)`](#fn-specmetricsexporterresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specmetricsexporterresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specmetricsexporterresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specmetricsexporterresourceswithrequestsmixin)
      * [`obj spec.metrics.exporter.securityContext`](#obj-specmetricsexportersecuritycontext)
        * [`fn withAllowPrivilegeEscalation(allowPrivilegeEscalation)`](#fn-specmetricsexportersecuritycontextwithallowprivilegeescalation)
        * [`fn withPrivileged(privileged)`](#fn-specmetricsexportersecuritycontextwithprivileged)
        * [`fn withReadOnlyRootFilesystem(readOnlyRootFilesystem)`](#fn-specmetricsexportersecuritycontextwithreadonlyrootfilesystem)
        * [`fn withRunAsGroup(runAsGroup)`](#fn-specmetricsexportersecuritycontextwithrunasgroup)
        * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specmetricsexportersecuritycontextwithrunasnonroot)
        * [`fn withRunAsUser(runAsUser)`](#fn-specmetricsexportersecuritycontextwithrunasuser)
        * [`obj spec.metrics.exporter.securityContext.capabilities`](#obj-specmetricsexportersecuritycontextcapabilities)
          * [`fn withAdd(add)`](#fn-specmetricsexportersecuritycontextcapabilitieswithadd)
          * [`fn withAddMixin(add)`](#fn-specmetricsexportersecuritycontextcapabilitieswithaddmixin)
          * [`fn withDrop(drop)`](#fn-specmetricsexportersecuritycontextcapabilitieswithdrop)
          * [`fn withDropMixin(drop)`](#fn-specmetricsexportersecuritycontextcapabilitieswithdropmixin)
      * [`obj spec.metrics.exporter.tolerations`](#obj-specmetricsexportertolerations)
        * [`fn withEffect(effect)`](#fn-specmetricsexportertolerationswitheffect)
        * [`fn withKey(key)`](#fn-specmetricsexportertolerationswithkey)
        * [`fn withOperator(operator)`](#fn-specmetricsexportertolerationswithoperator)
        * [`fn withTolerationSeconds(tolerationSeconds)`](#fn-specmetricsexportertolerationswithtolerationseconds)
        * [`fn withValue(value)`](#fn-specmetricsexportertolerationswithvalue)
    * [`obj spec.metrics.passwordSecretKeyRef`](#obj-specmetricspasswordsecretkeyref)
      * [`fn withGenerate(generate)`](#fn-specmetricspasswordsecretkeyrefwithgenerate)
      * [`fn withKey(key)`](#fn-specmetricspasswordsecretkeyrefwithkey)
      * [`fn withName(name)`](#fn-specmetricspasswordsecretkeyrefwithname)
    * [`obj spec.metrics.serviceMonitor`](#obj-specmetricsservicemonitor)
      * [`fn withInterval(interval)`](#fn-specmetricsservicemonitorwithinterval)
      * [`fn withJobLabel(jobLabel)`](#fn-specmetricsservicemonitorwithjoblabel)
      * [`fn withPrometheusRelease(prometheusRelease)`](#fn-specmetricsservicemonitorwithprometheusrelease)
      * [`fn withScrapeTimeout(scrapeTimeout)`](#fn-specmetricsservicemonitorwithscrapetimeout)
  * [`obj spec.myCnfConfigMapKeyRef`](#obj-specmycnfconfigmapkeyref)
    * [`fn withKey(key)`](#fn-specmycnfconfigmapkeyrefwithkey)
    * [`fn withName(name)`](#fn-specmycnfconfigmapkeyrefwithname)
  * [`obj spec.passwordHashSecretKeyRef`](#obj-specpasswordhashsecretkeyref)
    * [`fn withKey(key)`](#fn-specpasswordhashsecretkeyrefwithkey)
    * [`fn withName(name)`](#fn-specpasswordhashsecretkeyrefwithname)
  * [`obj spec.passwordPlugin`](#obj-specpasswordplugin)
    * [`obj spec.passwordPlugin.pluginArgSecretKeyRef`](#obj-specpasswordpluginpluginargsecretkeyref)
      * [`fn withKey(key)`](#fn-specpasswordpluginpluginargsecretkeyrefwithkey)
      * [`fn withName(name)`](#fn-specpasswordpluginpluginargsecretkeyrefwithname)
    * [`obj spec.passwordPlugin.pluginNameSecretKeyRef`](#obj-specpasswordpluginpluginnamesecretkeyref)
      * [`fn withKey(key)`](#fn-specpasswordpluginpluginnamesecretkeyrefwithkey)
      * [`fn withName(name)`](#fn-specpasswordpluginpluginnamesecretkeyrefwithname)
  * [`obj spec.passwordSecretKeyRef`](#obj-specpasswordsecretkeyref)
    * [`fn withGenerate(generate)`](#fn-specpasswordsecretkeyrefwithgenerate)
    * [`fn withKey(key)`](#fn-specpasswordsecretkeyrefwithkey)
    * [`fn withName(name)`](#fn-specpasswordsecretkeyrefwithname)
  * [`obj spec.podDisruptionBudget`](#obj-specpoddisruptionbudget)
    * [`fn withMaxUnavailable(maxUnavailable)`](#fn-specpoddisruptionbudgetwithmaxunavailable)
    * [`fn withMinAvailable(minAvailable)`](#fn-specpoddisruptionbudgetwithminavailable)
  * [`obj spec.podMetadata`](#obj-specpodmetadata)
    * [`fn withAnnotations(annotations)`](#fn-specpodmetadatawithannotations)
    * [`fn withAnnotationsMixin(annotations)`](#fn-specpodmetadatawithannotationsmixin)
    * [`fn withLabels(labels)`](#fn-specpodmetadatawithlabels)
    * [`fn withLabelsMixin(labels)`](#fn-specpodmetadatawithlabelsmixin)
  * [`obj spec.podSecurityContext`](#obj-specpodsecuritycontext)
    * [`fn withFsGroup(fsGroup)`](#fn-specpodsecuritycontextwithfsgroup)
    * [`fn withFsGroupChangePolicy(fsGroupChangePolicy)`](#fn-specpodsecuritycontextwithfsgroupchangepolicy)
    * [`fn withRunAsGroup(runAsGroup)`](#fn-specpodsecuritycontextwithrunasgroup)
    * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specpodsecuritycontextwithrunasnonroot)
    * [`fn withRunAsUser(runAsUser)`](#fn-specpodsecuritycontextwithrunasuser)
    * [`fn withSupplementalGroups(supplementalGroups)`](#fn-specpodsecuritycontextwithsupplementalgroups)
    * [`fn withSupplementalGroupsMixin(supplementalGroups)`](#fn-specpodsecuritycontextwithsupplementalgroupsmixin)
    * [`obj spec.podSecurityContext.appArmorProfile`](#obj-specpodsecuritycontextapparmorprofile)
      * [`fn withLocalhostProfile(localhostProfile)`](#fn-specpodsecuritycontextapparmorprofilewithlocalhostprofile)
      * [`fn withType(type)`](#fn-specpodsecuritycontextapparmorprofilewithtype)
    * [`obj spec.podSecurityContext.seLinuxOptions`](#obj-specpodsecuritycontextselinuxoptions)
      * [`fn withLevel(level)`](#fn-specpodsecuritycontextselinuxoptionswithlevel)
      * [`fn withRole(role)`](#fn-specpodsecuritycontextselinuxoptionswithrole)
      * [`fn withType(type)`](#fn-specpodsecuritycontextselinuxoptionswithtype)
      * [`fn withUser(user)`](#fn-specpodsecuritycontextselinuxoptionswithuser)
    * [`obj spec.podSecurityContext.seccompProfile`](#obj-specpodsecuritycontextseccompprofile)
      * [`fn withLocalhostProfile(localhostProfile)`](#fn-specpodsecuritycontextseccompprofilewithlocalhostprofile)
      * [`fn withType(type)`](#fn-specpodsecuritycontextseccompprofilewithtype)
  * [`obj spec.primaryConnection`](#obj-specprimaryconnection)
    * [`fn withParams(params)`](#fn-specprimaryconnectionwithparams)
    * [`fn withParamsMixin(params)`](#fn-specprimaryconnectionwithparamsmixin)
    * [`fn withPort(port)`](#fn-specprimaryconnectionwithport)
    * [`fn withSecretName(secretName)`](#fn-specprimaryconnectionwithsecretname)
    * [`fn withServiceName(serviceName)`](#fn-specprimaryconnectionwithservicename)
    * [`obj spec.primaryConnection.healthCheck`](#obj-specprimaryconnectionhealthcheck)
      * [`fn withInterval(interval)`](#fn-specprimaryconnectionhealthcheckwithinterval)
      * [`fn withRetryInterval(retryInterval)`](#fn-specprimaryconnectionhealthcheckwithretryinterval)
    * [`obj spec.primaryConnection.secretTemplate`](#obj-specprimaryconnectionsecrettemplate)
      * [`fn withDatabaseKey(databaseKey)`](#fn-specprimaryconnectionsecrettemplatewithdatabasekey)
      * [`fn withFormat(format)`](#fn-specprimaryconnectionsecrettemplatewithformat)
      * [`fn withHostKey(hostKey)`](#fn-specprimaryconnectionsecrettemplatewithhostkey)
      * [`fn withKey(key)`](#fn-specprimaryconnectionsecrettemplatewithkey)
      * [`fn withPasswordKey(passwordKey)`](#fn-specprimaryconnectionsecrettemplatewithpasswordkey)
      * [`fn withPortKey(portKey)`](#fn-specprimaryconnectionsecrettemplatewithportkey)
      * [`fn withUsernameKey(usernameKey)`](#fn-specprimaryconnectionsecrettemplatewithusernamekey)
      * [`obj spec.primaryConnection.secretTemplate.metadata`](#obj-specprimaryconnectionsecrettemplatemetadata)
        * [`fn withAnnotations(annotations)`](#fn-specprimaryconnectionsecrettemplatemetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specprimaryconnectionsecrettemplatemetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specprimaryconnectionsecrettemplatemetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specprimaryconnectionsecrettemplatemetadatawithlabelsmixin)
  * [`obj spec.primaryService`](#obj-specprimaryservice)
    * [`fn withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)`](#fn-specprimaryservicewithallocateloadbalancernodeports)
    * [`fn withExternalTrafficPolicy(externalTrafficPolicy)`](#fn-specprimaryservicewithexternaltrafficpolicy)
    * [`fn withLoadBalancerIP(loadBalancerIP)`](#fn-specprimaryservicewithloadbalancerip)
    * [`fn withLoadBalancerSourceRanges(loadBalancerSourceRanges)`](#fn-specprimaryservicewithloadbalancersourceranges)
    * [`fn withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)`](#fn-specprimaryservicewithloadbalancersourcerangesmixin)
    * [`fn withSessionAffinity(sessionAffinity)`](#fn-specprimaryservicewithsessionaffinity)
    * [`fn withType(type)`](#fn-specprimaryservicewithtype)
    * [`obj spec.primaryService.metadata`](#obj-specprimaryservicemetadata)
      * [`fn withAnnotations(annotations)`](#fn-specprimaryservicemetadatawithannotations)
      * [`fn withAnnotationsMixin(annotations)`](#fn-specprimaryservicemetadatawithannotationsmixin)
      * [`fn withLabels(labels)`](#fn-specprimaryservicemetadatawithlabels)
      * [`fn withLabelsMixin(labels)`](#fn-specprimaryservicemetadatawithlabelsmixin)
  * [`obj spec.readinessProbe`](#obj-specreadinessprobe)
    * [`fn withFailureThreshold(failureThreshold)`](#fn-specreadinessprobewithfailurethreshold)
    * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specreadinessprobewithinitialdelayseconds)
    * [`fn withPeriodSeconds(periodSeconds)`](#fn-specreadinessprobewithperiodseconds)
    * [`fn withSuccessThreshold(successThreshold)`](#fn-specreadinessprobewithsuccessthreshold)
    * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specreadinessprobewithtimeoutseconds)
    * [`obj spec.readinessProbe.exec`](#obj-specreadinessprobeexec)
      * [`fn withCommand(command)`](#fn-specreadinessprobeexecwithcommand)
      * [`fn withCommandMixin(command)`](#fn-specreadinessprobeexecwithcommandmixin)
    * [`obj spec.readinessProbe.httpGet`](#obj-specreadinessprobehttpget)
      * [`fn withHost(host)`](#fn-specreadinessprobehttpgetwithhost)
      * [`fn withPath(path)`](#fn-specreadinessprobehttpgetwithpath)
      * [`fn withPort(port)`](#fn-specreadinessprobehttpgetwithport)
      * [`fn withScheme(scheme)`](#fn-specreadinessprobehttpgetwithscheme)
    * [`obj spec.readinessProbe.tcpSocket`](#obj-specreadinessprobetcpsocket)
      * [`fn withHost(host)`](#fn-specreadinessprobetcpsocketwithhost)
      * [`fn withPort(port)`](#fn-specreadinessprobetcpsocketwithport)
  * [`obj spec.replication`](#obj-specreplication)
    * [`fn withEnabled(enabled)`](#fn-specreplicationwithenabled)
    * [`fn withGtidStrictMode(gtidStrictMode)`](#fn-specreplicationwithgtidstrictmode)
    * [`fn withSemiSyncAckTimeout(semiSyncAckTimeout)`](#fn-specreplicationwithsemisyncacktimeout)
    * [`fn withSemiSyncEnabled(semiSyncEnabled)`](#fn-specreplicationwithsemisyncenabled)
    * [`fn withSemiSyncWaitPoint(semiSyncWaitPoint)`](#fn-specreplicationwithsemisyncwaitpoint)
    * [`fn withStandaloneProbes(standaloneProbes)`](#fn-specreplicationwithstandaloneprobes)
    * [`fn withSyncBinlog(syncBinlog)`](#fn-specreplicationwithsyncbinlog)
    * [`obj spec.replication.agent`](#obj-specreplicationagent)
      * [`fn withArgs(args)`](#fn-specreplicationagentwithargs)
      * [`fn withArgsMixin(args)`](#fn-specreplicationagentwithargsmixin)
      * [`fn withCommand(command)`](#fn-specreplicationagentwithcommand)
      * [`fn withCommandMixin(command)`](#fn-specreplicationagentwithcommandmixin)
      * [`fn withEnv(env)`](#fn-specreplicationagentwithenv)
      * [`fn withEnvFrom(envFrom)`](#fn-specreplicationagentwithenvfrom)
      * [`fn withEnvFromMixin(envFrom)`](#fn-specreplicationagentwithenvfrommixin)
      * [`fn withEnvMixin(env)`](#fn-specreplicationagentwithenvmixin)
      * [`fn withGracefulShutdownTimeout(gracefulShutdownTimeout)`](#fn-specreplicationagentwithgracefulshutdowntimeout)
      * [`fn withImage(image)`](#fn-specreplicationagentwithimage)
      * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specreplicationagentwithimagepullpolicy)
      * [`fn withPort(port)`](#fn-specreplicationagentwithport)
      * [`fn withProbePort(probePort)`](#fn-specreplicationagentwithprobeport)
      * [`fn withVolumeMounts(volumeMounts)`](#fn-specreplicationagentwithvolumemounts)
      * [`fn withVolumeMountsMixin(volumeMounts)`](#fn-specreplicationagentwithvolumemountsmixin)
      * [`obj spec.replication.agent.basicAuth`](#obj-specreplicationagentbasicauth)
        * [`fn withEnabled(enabled)`](#fn-specreplicationagentbasicauthwithenabled)
        * [`fn withUsername(username)`](#fn-specreplicationagentbasicauthwithusername)
        * [`obj spec.replication.agent.basicAuth.passwordSecretKeyRef`](#obj-specreplicationagentbasicauthpasswordsecretkeyref)
          * [`fn withGenerate(generate)`](#fn-specreplicationagentbasicauthpasswordsecretkeyrefwithgenerate)
          * [`fn withKey(key)`](#fn-specreplicationagentbasicauthpasswordsecretkeyrefwithkey)
          * [`fn withName(name)`](#fn-specreplicationagentbasicauthpasswordsecretkeyrefwithname)
      * [`obj spec.replication.agent.env`](#obj-specreplicationagentenv)
        * [`fn withName(name)`](#fn-specreplicationagentenvwithname)
        * [`fn withValue(value)`](#fn-specreplicationagentenvwithvalue)
        * [`obj spec.replication.agent.env.valueFrom`](#obj-specreplicationagentenvvaluefrom)
          * [`obj spec.replication.agent.env.valueFrom.configMapKeyRef`](#obj-specreplicationagentenvvaluefromconfigmapkeyref)
            * [`fn withKey(key)`](#fn-specreplicationagentenvvaluefromconfigmapkeyrefwithkey)
            * [`fn withName(name)`](#fn-specreplicationagentenvvaluefromconfigmapkeyrefwithname)
          * [`obj spec.replication.agent.env.valueFrom.fieldRef`](#obj-specreplicationagentenvvaluefromfieldref)
            * [`fn withApiVersion(apiVersion)`](#fn-specreplicationagentenvvaluefromfieldrefwithapiversion)
            * [`fn withFieldPath(fieldPath)`](#fn-specreplicationagentenvvaluefromfieldrefwithfieldpath)
          * [`obj spec.replication.agent.env.valueFrom.secretKeyRef`](#obj-specreplicationagentenvvaluefromsecretkeyref)
            * [`fn withKey(key)`](#fn-specreplicationagentenvvaluefromsecretkeyrefwithkey)
            * [`fn withName(name)`](#fn-specreplicationagentenvvaluefromsecretkeyrefwithname)
      * [`obj spec.replication.agent.envFrom`](#obj-specreplicationagentenvfrom)
        * [`fn withPrefix(prefix)`](#fn-specreplicationagentenvfromwithprefix)
        * [`obj spec.replication.agent.envFrom.configMapRef`](#obj-specreplicationagentenvfromconfigmapref)
          * [`fn withName(name)`](#fn-specreplicationagentenvfromconfigmaprefwithname)
        * [`obj spec.replication.agent.envFrom.secretRef`](#obj-specreplicationagentenvfromsecretref)
          * [`fn withName(name)`](#fn-specreplicationagentenvfromsecretrefwithname)
      * [`obj spec.replication.agent.kubernetesAuth`](#obj-specreplicationagentkubernetesauth)
        * [`fn withAuthDelegatorRoleName(authDelegatorRoleName)`](#fn-specreplicationagentkubernetesauthwithauthdelegatorrolename)
        * [`fn withEnabled(enabled)`](#fn-specreplicationagentkubernetesauthwithenabled)
      * [`obj spec.replication.agent.livenessProbe`](#obj-specreplicationagentlivenessprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specreplicationagentlivenessprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specreplicationagentlivenessprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specreplicationagentlivenessprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specreplicationagentlivenessprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specreplicationagentlivenessprobewithtimeoutseconds)
        * [`obj spec.replication.agent.livenessProbe.exec`](#obj-specreplicationagentlivenessprobeexec)
          * [`fn withCommand(command)`](#fn-specreplicationagentlivenessprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specreplicationagentlivenessprobeexecwithcommandmixin)
        * [`obj spec.replication.agent.livenessProbe.httpGet`](#obj-specreplicationagentlivenessprobehttpget)
          * [`fn withHost(host)`](#fn-specreplicationagentlivenessprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specreplicationagentlivenessprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specreplicationagentlivenessprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specreplicationagentlivenessprobehttpgetwithscheme)
        * [`obj spec.replication.agent.livenessProbe.tcpSocket`](#obj-specreplicationagentlivenessprobetcpsocket)
          * [`fn withHost(host)`](#fn-specreplicationagentlivenessprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specreplicationagentlivenessprobetcpsocketwithport)
      * [`obj spec.replication.agent.readinessProbe`](#obj-specreplicationagentreadinessprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specreplicationagentreadinessprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specreplicationagentreadinessprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specreplicationagentreadinessprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specreplicationagentreadinessprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specreplicationagentreadinessprobewithtimeoutseconds)
        * [`obj spec.replication.agent.readinessProbe.exec`](#obj-specreplicationagentreadinessprobeexec)
          * [`fn withCommand(command)`](#fn-specreplicationagentreadinessprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specreplicationagentreadinessprobeexecwithcommandmixin)
        * [`obj spec.replication.agent.readinessProbe.httpGet`](#obj-specreplicationagentreadinessprobehttpget)
          * [`fn withHost(host)`](#fn-specreplicationagentreadinessprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specreplicationagentreadinessprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specreplicationagentreadinessprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specreplicationagentreadinessprobehttpgetwithscheme)
        * [`obj spec.replication.agent.readinessProbe.tcpSocket`](#obj-specreplicationagentreadinessprobetcpsocket)
          * [`fn withHost(host)`](#fn-specreplicationagentreadinessprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specreplicationagentreadinessprobetcpsocketwithport)
      * [`obj spec.replication.agent.resources`](#obj-specreplicationagentresources)
        * [`fn withLimits(limits)`](#fn-specreplicationagentresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specreplicationagentresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specreplicationagentresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specreplicationagentresourceswithrequestsmixin)
      * [`obj spec.replication.agent.securityContext`](#obj-specreplicationagentsecuritycontext)
        * [`fn withAllowPrivilegeEscalation(allowPrivilegeEscalation)`](#fn-specreplicationagentsecuritycontextwithallowprivilegeescalation)
        * [`fn withPrivileged(privileged)`](#fn-specreplicationagentsecuritycontextwithprivileged)
        * [`fn withReadOnlyRootFilesystem(readOnlyRootFilesystem)`](#fn-specreplicationagentsecuritycontextwithreadonlyrootfilesystem)
        * [`fn withRunAsGroup(runAsGroup)`](#fn-specreplicationagentsecuritycontextwithrunasgroup)
        * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specreplicationagentsecuritycontextwithrunasnonroot)
        * [`fn withRunAsUser(runAsUser)`](#fn-specreplicationagentsecuritycontextwithrunasuser)
        * [`obj spec.replication.agent.securityContext.capabilities`](#obj-specreplicationagentsecuritycontextcapabilities)
          * [`fn withAdd(add)`](#fn-specreplicationagentsecuritycontextcapabilitieswithadd)
          * [`fn withAddMixin(add)`](#fn-specreplicationagentsecuritycontextcapabilitieswithaddmixin)
          * [`fn withDrop(drop)`](#fn-specreplicationagentsecuritycontextcapabilitieswithdrop)
          * [`fn withDropMixin(drop)`](#fn-specreplicationagentsecuritycontextcapabilitieswithdropmixin)
      * [`obj spec.replication.agent.startupProbe`](#obj-specreplicationagentstartupprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specreplicationagentstartupprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specreplicationagentstartupprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specreplicationagentstartupprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specreplicationagentstartupprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specreplicationagentstartupprobewithtimeoutseconds)
        * [`obj spec.replication.agent.startupProbe.exec`](#obj-specreplicationagentstartupprobeexec)
          * [`fn withCommand(command)`](#fn-specreplicationagentstartupprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specreplicationagentstartupprobeexecwithcommandmixin)
        * [`obj spec.replication.agent.startupProbe.httpGet`](#obj-specreplicationagentstartupprobehttpget)
          * [`fn withHost(host)`](#fn-specreplicationagentstartupprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specreplicationagentstartupprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specreplicationagentstartupprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specreplicationagentstartupprobehttpgetwithscheme)
        * [`obj spec.replication.agent.startupProbe.tcpSocket`](#obj-specreplicationagentstartupprobetcpsocket)
          * [`fn withHost(host)`](#fn-specreplicationagentstartupprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specreplicationagentstartupprobetcpsocketwithport)
      * [`obj spec.replication.agent.volumeMounts`](#obj-specreplicationagentvolumemounts)
        * [`fn withMountPath(mountPath)`](#fn-specreplicationagentvolumemountswithmountpath)
        * [`fn withName(name)`](#fn-specreplicationagentvolumemountswithname)
        * [`fn withReadOnly(readOnly)`](#fn-specreplicationagentvolumemountswithreadonly)
        * [`fn withSubPath(subPath)`](#fn-specreplicationagentvolumemountswithsubpath)
    * [`obj spec.replication.initContainer`](#obj-specreplicationinitcontainer)
      * [`fn withArgs(args)`](#fn-specreplicationinitcontainerwithargs)
      * [`fn withArgsMixin(args)`](#fn-specreplicationinitcontainerwithargsmixin)
      * [`fn withCommand(command)`](#fn-specreplicationinitcontainerwithcommand)
      * [`fn withCommandMixin(command)`](#fn-specreplicationinitcontainerwithcommandmixin)
      * [`fn withEnv(env)`](#fn-specreplicationinitcontainerwithenv)
      * [`fn withEnvFrom(envFrom)`](#fn-specreplicationinitcontainerwithenvfrom)
      * [`fn withEnvFromMixin(envFrom)`](#fn-specreplicationinitcontainerwithenvfrommixin)
      * [`fn withEnvMixin(env)`](#fn-specreplicationinitcontainerwithenvmixin)
      * [`fn withImage(image)`](#fn-specreplicationinitcontainerwithimage)
      * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specreplicationinitcontainerwithimagepullpolicy)
      * [`fn withVolumeMounts(volumeMounts)`](#fn-specreplicationinitcontainerwithvolumemounts)
      * [`fn withVolumeMountsMixin(volumeMounts)`](#fn-specreplicationinitcontainerwithvolumemountsmixin)
      * [`obj spec.replication.initContainer.env`](#obj-specreplicationinitcontainerenv)
        * [`fn withName(name)`](#fn-specreplicationinitcontainerenvwithname)
        * [`fn withValue(value)`](#fn-specreplicationinitcontainerenvwithvalue)
        * [`obj spec.replication.initContainer.env.valueFrom`](#obj-specreplicationinitcontainerenvvaluefrom)
          * [`obj spec.replication.initContainer.env.valueFrom.configMapKeyRef`](#obj-specreplicationinitcontainerenvvaluefromconfigmapkeyref)
            * [`fn withKey(key)`](#fn-specreplicationinitcontainerenvvaluefromconfigmapkeyrefwithkey)
            * [`fn withName(name)`](#fn-specreplicationinitcontainerenvvaluefromconfigmapkeyrefwithname)
          * [`obj spec.replication.initContainer.env.valueFrom.fieldRef`](#obj-specreplicationinitcontainerenvvaluefromfieldref)
            * [`fn withApiVersion(apiVersion)`](#fn-specreplicationinitcontainerenvvaluefromfieldrefwithapiversion)
            * [`fn withFieldPath(fieldPath)`](#fn-specreplicationinitcontainerenvvaluefromfieldrefwithfieldpath)
          * [`obj spec.replication.initContainer.env.valueFrom.secretKeyRef`](#obj-specreplicationinitcontainerenvvaluefromsecretkeyref)
            * [`fn withKey(key)`](#fn-specreplicationinitcontainerenvvaluefromsecretkeyrefwithkey)
            * [`fn withName(name)`](#fn-specreplicationinitcontainerenvvaluefromsecretkeyrefwithname)
      * [`obj spec.replication.initContainer.envFrom`](#obj-specreplicationinitcontainerenvfrom)
        * [`fn withPrefix(prefix)`](#fn-specreplicationinitcontainerenvfromwithprefix)
        * [`obj spec.replication.initContainer.envFrom.configMapRef`](#obj-specreplicationinitcontainerenvfromconfigmapref)
          * [`fn withName(name)`](#fn-specreplicationinitcontainerenvfromconfigmaprefwithname)
        * [`obj spec.replication.initContainer.envFrom.secretRef`](#obj-specreplicationinitcontainerenvfromsecretref)
          * [`fn withName(name)`](#fn-specreplicationinitcontainerenvfromsecretrefwithname)
      * [`obj spec.replication.initContainer.livenessProbe`](#obj-specreplicationinitcontainerlivenessprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specreplicationinitcontainerlivenessprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specreplicationinitcontainerlivenessprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specreplicationinitcontainerlivenessprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specreplicationinitcontainerlivenessprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specreplicationinitcontainerlivenessprobewithtimeoutseconds)
        * [`obj spec.replication.initContainer.livenessProbe.exec`](#obj-specreplicationinitcontainerlivenessprobeexec)
          * [`fn withCommand(command)`](#fn-specreplicationinitcontainerlivenessprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specreplicationinitcontainerlivenessprobeexecwithcommandmixin)
        * [`obj spec.replication.initContainer.livenessProbe.httpGet`](#obj-specreplicationinitcontainerlivenessprobehttpget)
          * [`fn withHost(host)`](#fn-specreplicationinitcontainerlivenessprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specreplicationinitcontainerlivenessprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specreplicationinitcontainerlivenessprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specreplicationinitcontainerlivenessprobehttpgetwithscheme)
        * [`obj spec.replication.initContainer.livenessProbe.tcpSocket`](#obj-specreplicationinitcontainerlivenessprobetcpsocket)
          * [`fn withHost(host)`](#fn-specreplicationinitcontainerlivenessprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specreplicationinitcontainerlivenessprobetcpsocketwithport)
      * [`obj spec.replication.initContainer.readinessProbe`](#obj-specreplicationinitcontainerreadinessprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specreplicationinitcontainerreadinessprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specreplicationinitcontainerreadinessprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specreplicationinitcontainerreadinessprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specreplicationinitcontainerreadinessprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specreplicationinitcontainerreadinessprobewithtimeoutseconds)
        * [`obj spec.replication.initContainer.readinessProbe.exec`](#obj-specreplicationinitcontainerreadinessprobeexec)
          * [`fn withCommand(command)`](#fn-specreplicationinitcontainerreadinessprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specreplicationinitcontainerreadinessprobeexecwithcommandmixin)
        * [`obj spec.replication.initContainer.readinessProbe.httpGet`](#obj-specreplicationinitcontainerreadinessprobehttpget)
          * [`fn withHost(host)`](#fn-specreplicationinitcontainerreadinessprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specreplicationinitcontainerreadinessprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specreplicationinitcontainerreadinessprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specreplicationinitcontainerreadinessprobehttpgetwithscheme)
        * [`obj spec.replication.initContainer.readinessProbe.tcpSocket`](#obj-specreplicationinitcontainerreadinessprobetcpsocket)
          * [`fn withHost(host)`](#fn-specreplicationinitcontainerreadinessprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specreplicationinitcontainerreadinessprobetcpsocketwithport)
      * [`obj spec.replication.initContainer.resources`](#obj-specreplicationinitcontainerresources)
        * [`fn withLimits(limits)`](#fn-specreplicationinitcontainerresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specreplicationinitcontainerresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specreplicationinitcontainerresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specreplicationinitcontainerresourceswithrequestsmixin)
      * [`obj spec.replication.initContainer.securityContext`](#obj-specreplicationinitcontainersecuritycontext)
        * [`fn withAllowPrivilegeEscalation(allowPrivilegeEscalation)`](#fn-specreplicationinitcontainersecuritycontextwithallowprivilegeescalation)
        * [`fn withPrivileged(privileged)`](#fn-specreplicationinitcontainersecuritycontextwithprivileged)
        * [`fn withReadOnlyRootFilesystem(readOnlyRootFilesystem)`](#fn-specreplicationinitcontainersecuritycontextwithreadonlyrootfilesystem)
        * [`fn withRunAsGroup(runAsGroup)`](#fn-specreplicationinitcontainersecuritycontextwithrunasgroup)
        * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specreplicationinitcontainersecuritycontextwithrunasnonroot)
        * [`fn withRunAsUser(runAsUser)`](#fn-specreplicationinitcontainersecuritycontextwithrunasuser)
        * [`obj spec.replication.initContainer.securityContext.capabilities`](#obj-specreplicationinitcontainersecuritycontextcapabilities)
          * [`fn withAdd(add)`](#fn-specreplicationinitcontainersecuritycontextcapabilitieswithadd)
          * [`fn withAddMixin(add)`](#fn-specreplicationinitcontainersecuritycontextcapabilitieswithaddmixin)
          * [`fn withDrop(drop)`](#fn-specreplicationinitcontainersecuritycontextcapabilitieswithdrop)
          * [`fn withDropMixin(drop)`](#fn-specreplicationinitcontainersecuritycontextcapabilitieswithdropmixin)
      * [`obj spec.replication.initContainer.startupProbe`](#obj-specreplicationinitcontainerstartupprobe)
        * [`fn withFailureThreshold(failureThreshold)`](#fn-specreplicationinitcontainerstartupprobewithfailurethreshold)
        * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specreplicationinitcontainerstartupprobewithinitialdelayseconds)
        * [`fn withPeriodSeconds(periodSeconds)`](#fn-specreplicationinitcontainerstartupprobewithperiodseconds)
        * [`fn withSuccessThreshold(successThreshold)`](#fn-specreplicationinitcontainerstartupprobewithsuccessthreshold)
        * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specreplicationinitcontainerstartupprobewithtimeoutseconds)
        * [`obj spec.replication.initContainer.startupProbe.exec`](#obj-specreplicationinitcontainerstartupprobeexec)
          * [`fn withCommand(command)`](#fn-specreplicationinitcontainerstartupprobeexecwithcommand)
          * [`fn withCommandMixin(command)`](#fn-specreplicationinitcontainerstartupprobeexecwithcommandmixin)
        * [`obj spec.replication.initContainer.startupProbe.httpGet`](#obj-specreplicationinitcontainerstartupprobehttpget)
          * [`fn withHost(host)`](#fn-specreplicationinitcontainerstartupprobehttpgetwithhost)
          * [`fn withPath(path)`](#fn-specreplicationinitcontainerstartupprobehttpgetwithpath)
          * [`fn withPort(port)`](#fn-specreplicationinitcontainerstartupprobehttpgetwithport)
          * [`fn withScheme(scheme)`](#fn-specreplicationinitcontainerstartupprobehttpgetwithscheme)
        * [`obj spec.replication.initContainer.startupProbe.tcpSocket`](#obj-specreplicationinitcontainerstartupprobetcpsocket)
          * [`fn withHost(host)`](#fn-specreplicationinitcontainerstartupprobetcpsocketwithhost)
          * [`fn withPort(port)`](#fn-specreplicationinitcontainerstartupprobetcpsocketwithport)
      * [`obj spec.replication.initContainer.volumeMounts`](#obj-specreplicationinitcontainervolumemounts)
        * [`fn withMountPath(mountPath)`](#fn-specreplicationinitcontainervolumemountswithmountpath)
        * [`fn withName(name)`](#fn-specreplicationinitcontainervolumemountswithname)
        * [`fn withReadOnly(readOnly)`](#fn-specreplicationinitcontainervolumemountswithreadonly)
        * [`fn withSubPath(subPath)`](#fn-specreplicationinitcontainervolumemountswithsubpath)
    * [`obj spec.replication.primary`](#obj-specreplicationprimary)
      * [`fn withAutoFailover(autoFailover)`](#fn-specreplicationprimarywithautofailover)
      * [`fn withAutoFailoverDelay(autoFailoverDelay)`](#fn-specreplicationprimarywithautofailoverdelay)
      * [`fn withPodIndex(podIndex)`](#fn-specreplicationprimarywithpodindex)
    * [`obj spec.replication.replica`](#obj-specreplicationreplica)
      * [`fn withConnectionRetrySeconds(connectionRetrySeconds)`](#fn-specreplicationreplicawithconnectionretryseconds)
      * [`fn withGtid(gtid)`](#fn-specreplicationreplicawithgtid)
      * [`fn withMaxLagSeconds(maxLagSeconds)`](#fn-specreplicationreplicawithmaxlagseconds)
      * [`fn withSyncTimeout(syncTimeout)`](#fn-specreplicationreplicawithsynctimeout)
      * [`obj spec.replication.replica.bootstrapFrom`](#obj-specreplicationreplicabootstrapfrom)
        * [`obj spec.replication.replica.bootstrapFrom.physicalBackupTemplateRef`](#obj-specreplicationreplicabootstrapfromphysicalbackuptemplateref)
          * [`fn withName(name)`](#fn-specreplicationreplicabootstrapfromphysicalbackuptemplaterefwithname)
        * [`obj spec.replication.replica.bootstrapFrom.restoreJob`](#obj-specreplicationreplicabootstrapfromrestorejob)
          * [`fn withArgs(args)`](#fn-specreplicationreplicabootstrapfromrestorejobwithargs)
          * [`fn withArgsMixin(args)`](#fn-specreplicationreplicabootstrapfromrestorejobwithargsmixin)
          * [`fn withNodeSelector(nodeSelector)`](#fn-specreplicationreplicabootstrapfromrestorejobwithnodeselector)
          * [`fn withNodeSelectorMixin(nodeSelector)`](#fn-specreplicationreplicabootstrapfromrestorejobwithnodeselectormixin)
          * [`fn withTolerations(tolerations)`](#fn-specreplicationreplicabootstrapfromrestorejobwithtolerations)
          * [`fn withTolerationsMixin(tolerations)`](#fn-specreplicationreplicabootstrapfromrestorejobwithtolerationsmixin)
          * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity`](#obj-specreplicationreplicabootstrapfromrestorejobaffinity)
            * [`fn withAntiAffinityEnabled(antiAffinityEnabled)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitywithantiaffinityenabled)
            * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinity)
              * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitywithpreferredduringschedulingignoredduringexecution)
              * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
              * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecution)
                * [`fn withWeight(weight)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionwithweight)
                * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreference)
                  * [`fn withMatchExpressions(matchExpressions)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressions)
                  * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchexpressionsmixin)
                  * [`fn withMatchFields(matchFields)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfields)
                  * [`fn withMatchFieldsMixin(matchFields)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencewithmatchfieldsmixin)
                  * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressions)
                    * [`fn withKey(key)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithkey)
                    * [`fn withOperator(operator)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithoperator)
                    * [`fn withValues(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvalues)
                    * [`fn withValuesMixin(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchexpressionswithvaluesmixin)
                  * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfields)
                    * [`fn withKey(key)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithkey)
                    * [`fn withOperator(operator)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithoperator)
                    * [`fn withValues(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvalues)
                    * [`fn withValuesMixin(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinitypreferredduringschedulingignoredduringexecutionpreferencematchfieldswithvaluesmixin)
              * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecution)
                * [`fn withNodeSelectorTerms(nodeSelectorTerms)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectorterms)
                * [`fn withNodeSelectorTermsMixin(nodeSelectorTerms)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionwithnodeselectortermsmixin)
                * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectorterms)
                  * [`fn withMatchExpressions(matchExpressions)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressions)
                  * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchexpressionsmixin)
                  * [`fn withMatchFields(matchFields)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfields)
                  * [`fn withMatchFieldsMixin(matchFields)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermswithmatchfieldsmixin)
                  * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressions)
                    * [`fn withKey(key)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithkey)
                    * [`fn withOperator(operator)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithoperator)
                    * [`fn withValues(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvalues)
                    * [`fn withValuesMixin(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchexpressionswithvaluesmixin)
                  * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfields)
                    * [`fn withKey(key)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithkey)
                    * [`fn withOperator(operator)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithoperator)
                    * [`fn withValues(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvalues)
                    * [`fn withValuesMixin(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitynodeaffinityrequiredduringschedulingignoredduringexecutionnodeselectortermsmatchfieldswithvaluesmixin)
            * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinity)
              * [`fn withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecution)
              * [`fn withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitywithpreferredduringschedulingignoredduringexecutionmixin)
              * [`fn withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecution)
              * [`fn withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitywithrequiredduringschedulingignoredduringexecutionmixin)
              * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecution)
                * [`fn withWeight(weight)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionwithweight)
                * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinityterm)
                  * [`fn withTopologyKey(topologyKey)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermwithtopologykey)
                  * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselector)
                    * [`fn withMatchExpressions(matchExpressions)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressions)
                    * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchexpressionsmixin)
                    * [`fn withMatchLabels(matchLabels)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabels)
                    * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectorwithmatchlabelsmixin)
                    * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressions)
                      * [`fn withKey(key)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithkey)
                      * [`fn withOperator(operator)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithoperator)
                      * [`fn withValues(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvalues)
                      * [`fn withValuesMixin(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinitypreferredduringschedulingignoredduringexecutionpodaffinitytermlabelselectormatchexpressionswithvaluesmixin)
              * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecution)
                * [`fn withTopologyKey(topologyKey)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionwithtopologykey)
                * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselector)
                  * [`fn withMatchExpressions(matchExpressions)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressions)
                  * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchexpressionsmixin)
                  * [`fn withMatchLabels(matchLabels)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabels)
                  * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectorwithmatchlabelsmixin)
                  * [`obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions`](#obj-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressions)
                    * [`fn withKey(key)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithkey)
                    * [`fn withOperator(operator)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithoperator)
                    * [`fn withValues(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvalues)
                    * [`fn withValuesMixin(values)`](#fn-specreplicationreplicabootstrapfromrestorejobaffinitypodantiaffinityrequiredduringschedulingignoredduringexecutionlabelselectormatchexpressionswithvaluesmixin)
          * [`obj spec.replication.replica.bootstrapFrom.restoreJob.metadata`](#obj-specreplicationreplicabootstrapfromrestorejobmetadata)
            * [`fn withAnnotations(annotations)`](#fn-specreplicationreplicabootstrapfromrestorejobmetadatawithannotations)
            * [`fn withAnnotationsMixin(annotations)`](#fn-specreplicationreplicabootstrapfromrestorejobmetadatawithannotationsmixin)
            * [`fn withLabels(labels)`](#fn-specreplicationreplicabootstrapfromrestorejobmetadatawithlabels)
            * [`fn withLabelsMixin(labels)`](#fn-specreplicationreplicabootstrapfromrestorejobmetadatawithlabelsmixin)
          * [`obj spec.replication.replica.bootstrapFrom.restoreJob.resources`](#obj-specreplicationreplicabootstrapfromrestorejobresources)
            * [`fn withLimits(limits)`](#fn-specreplicationreplicabootstrapfromrestorejobresourceswithlimits)
            * [`fn withLimitsMixin(limits)`](#fn-specreplicationreplicabootstrapfromrestorejobresourceswithlimitsmixin)
            * [`fn withRequests(requests)`](#fn-specreplicationreplicabootstrapfromrestorejobresourceswithrequests)
            * [`fn withRequestsMixin(requests)`](#fn-specreplicationreplicabootstrapfromrestorejobresourceswithrequestsmixin)
          * [`obj spec.replication.replica.bootstrapFrom.restoreJob.tolerations`](#obj-specreplicationreplicabootstrapfromrestorejobtolerations)
            * [`fn withEffect(effect)`](#fn-specreplicationreplicabootstrapfromrestorejobtolerationswitheffect)
            * [`fn withKey(key)`](#fn-specreplicationreplicabootstrapfromrestorejobtolerationswithkey)
            * [`fn withOperator(operator)`](#fn-specreplicationreplicabootstrapfromrestorejobtolerationswithoperator)
            * [`fn withTolerationSeconds(tolerationSeconds)`](#fn-specreplicationreplicabootstrapfromrestorejobtolerationswithtolerationseconds)
            * [`fn withValue(value)`](#fn-specreplicationreplicabootstrapfromrestorejobtolerationswithvalue)
      * [`obj spec.replication.replica.recovery`](#obj-specreplicationreplicarecovery)
        * [`fn withEnabled(enabled)`](#fn-specreplicationreplicarecoverywithenabled)
        * [`fn withErrorDurationThreshold(errorDurationThreshold)`](#fn-specreplicationreplicarecoverywitherrordurationthreshold)
      * [`obj spec.replication.replica.replPasswordSecretKeyRef`](#obj-specreplicationreplicareplpasswordsecretkeyref)
        * [`fn withGenerate(generate)`](#fn-specreplicationreplicareplpasswordsecretkeyrefwithgenerate)
        * [`fn withKey(key)`](#fn-specreplicationreplicareplpasswordsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specreplicationreplicareplpasswordsecretkeyrefwithname)
  * [`obj spec.resources`](#obj-specresources)
    * [`fn withLimits(limits)`](#fn-specresourceswithlimits)
    * [`fn withLimitsMixin(limits)`](#fn-specresourceswithlimitsmixin)
    * [`fn withRequests(requests)`](#fn-specresourceswithrequests)
    * [`fn withRequestsMixin(requests)`](#fn-specresourceswithrequestsmixin)
  * [`obj spec.rootPasswordSecretKeyRef`](#obj-specrootpasswordsecretkeyref)
    * [`fn withGenerate(generate)`](#fn-specrootpasswordsecretkeyrefwithgenerate)
    * [`fn withKey(key)`](#fn-specrootpasswordsecretkeyrefwithkey)
    * [`fn withName(name)`](#fn-specrootpasswordsecretkeyrefwithname)
  * [`obj spec.secondaryConnection`](#obj-specsecondaryconnection)
    * [`fn withParams(params)`](#fn-specsecondaryconnectionwithparams)
    * [`fn withParamsMixin(params)`](#fn-specsecondaryconnectionwithparamsmixin)
    * [`fn withPort(port)`](#fn-specsecondaryconnectionwithport)
    * [`fn withSecretName(secretName)`](#fn-specsecondaryconnectionwithsecretname)
    * [`fn withServiceName(serviceName)`](#fn-specsecondaryconnectionwithservicename)
    * [`obj spec.secondaryConnection.healthCheck`](#obj-specsecondaryconnectionhealthcheck)
      * [`fn withInterval(interval)`](#fn-specsecondaryconnectionhealthcheckwithinterval)
      * [`fn withRetryInterval(retryInterval)`](#fn-specsecondaryconnectionhealthcheckwithretryinterval)
    * [`obj spec.secondaryConnection.secretTemplate`](#obj-specsecondaryconnectionsecrettemplate)
      * [`fn withDatabaseKey(databaseKey)`](#fn-specsecondaryconnectionsecrettemplatewithdatabasekey)
      * [`fn withFormat(format)`](#fn-specsecondaryconnectionsecrettemplatewithformat)
      * [`fn withHostKey(hostKey)`](#fn-specsecondaryconnectionsecrettemplatewithhostkey)
      * [`fn withKey(key)`](#fn-specsecondaryconnectionsecrettemplatewithkey)
      * [`fn withPasswordKey(passwordKey)`](#fn-specsecondaryconnectionsecrettemplatewithpasswordkey)
      * [`fn withPortKey(portKey)`](#fn-specsecondaryconnectionsecrettemplatewithportkey)
      * [`fn withUsernameKey(usernameKey)`](#fn-specsecondaryconnectionsecrettemplatewithusernamekey)
      * [`obj spec.secondaryConnection.secretTemplate.metadata`](#obj-specsecondaryconnectionsecrettemplatemetadata)
        * [`fn withAnnotations(annotations)`](#fn-specsecondaryconnectionsecrettemplatemetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specsecondaryconnectionsecrettemplatemetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specsecondaryconnectionsecrettemplatemetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specsecondaryconnectionsecrettemplatemetadatawithlabelsmixin)
  * [`obj spec.secondaryService`](#obj-specsecondaryservice)
    * [`fn withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)`](#fn-specsecondaryservicewithallocateloadbalancernodeports)
    * [`fn withExternalTrafficPolicy(externalTrafficPolicy)`](#fn-specsecondaryservicewithexternaltrafficpolicy)
    * [`fn withLoadBalancerIP(loadBalancerIP)`](#fn-specsecondaryservicewithloadbalancerip)
    * [`fn withLoadBalancerSourceRanges(loadBalancerSourceRanges)`](#fn-specsecondaryservicewithloadbalancersourceranges)
    * [`fn withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)`](#fn-specsecondaryservicewithloadbalancersourcerangesmixin)
    * [`fn withSessionAffinity(sessionAffinity)`](#fn-specsecondaryservicewithsessionaffinity)
    * [`fn withType(type)`](#fn-specsecondaryservicewithtype)
    * [`obj spec.secondaryService.metadata`](#obj-specsecondaryservicemetadata)
      * [`fn withAnnotations(annotations)`](#fn-specsecondaryservicemetadatawithannotations)
      * [`fn withAnnotationsMixin(annotations)`](#fn-specsecondaryservicemetadatawithannotationsmixin)
      * [`fn withLabels(labels)`](#fn-specsecondaryservicemetadatawithlabels)
      * [`fn withLabelsMixin(labels)`](#fn-specsecondaryservicemetadatawithlabelsmixin)
  * [`obj spec.securityContext`](#obj-specsecuritycontext)
    * [`fn withAllowPrivilegeEscalation(allowPrivilegeEscalation)`](#fn-specsecuritycontextwithallowprivilegeescalation)
    * [`fn withPrivileged(privileged)`](#fn-specsecuritycontextwithprivileged)
    * [`fn withReadOnlyRootFilesystem(readOnlyRootFilesystem)`](#fn-specsecuritycontextwithreadonlyrootfilesystem)
    * [`fn withRunAsGroup(runAsGroup)`](#fn-specsecuritycontextwithrunasgroup)
    * [`fn withRunAsNonRoot(runAsNonRoot)`](#fn-specsecuritycontextwithrunasnonroot)
    * [`fn withRunAsUser(runAsUser)`](#fn-specsecuritycontextwithrunasuser)
    * [`obj spec.securityContext.capabilities`](#obj-specsecuritycontextcapabilities)
      * [`fn withAdd(add)`](#fn-specsecuritycontextcapabilitieswithadd)
      * [`fn withAddMixin(add)`](#fn-specsecuritycontextcapabilitieswithaddmixin)
      * [`fn withDrop(drop)`](#fn-specsecuritycontextcapabilitieswithdrop)
      * [`fn withDropMixin(drop)`](#fn-specsecuritycontextcapabilitieswithdropmixin)
  * [`obj spec.service`](#obj-specservice)
    * [`fn withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)`](#fn-specservicewithallocateloadbalancernodeports)
    * [`fn withExternalTrafficPolicy(externalTrafficPolicy)`](#fn-specservicewithexternaltrafficpolicy)
    * [`fn withLoadBalancerIP(loadBalancerIP)`](#fn-specservicewithloadbalancerip)
    * [`fn withLoadBalancerSourceRanges(loadBalancerSourceRanges)`](#fn-specservicewithloadbalancersourceranges)
    * [`fn withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)`](#fn-specservicewithloadbalancersourcerangesmixin)
    * [`fn withSessionAffinity(sessionAffinity)`](#fn-specservicewithsessionaffinity)
    * [`fn withType(type)`](#fn-specservicewithtype)
    * [`obj spec.service.metadata`](#obj-specservicemetadata)
      * [`fn withAnnotations(annotations)`](#fn-specservicemetadatawithannotations)
      * [`fn withAnnotationsMixin(annotations)`](#fn-specservicemetadatawithannotationsmixin)
      * [`fn withLabels(labels)`](#fn-specservicemetadatawithlabels)
      * [`fn withLabelsMixin(labels)`](#fn-specservicemetadatawithlabelsmixin)
  * [`obj spec.servicePorts`](#obj-specserviceports)
    * [`fn withName(name)`](#fn-specserviceportswithname)
    * [`fn withPort(port)`](#fn-specserviceportswithport)
  * [`obj spec.sidecarContainers`](#obj-specsidecarcontainers)
    * [`fn withArgs(args)`](#fn-specsidecarcontainerswithargs)
    * [`fn withArgsMixin(args)`](#fn-specsidecarcontainerswithargsmixin)
    * [`fn withCommand(command)`](#fn-specsidecarcontainerswithcommand)
    * [`fn withCommandMixin(command)`](#fn-specsidecarcontainerswithcommandmixin)
    * [`fn withEnv(env)`](#fn-specsidecarcontainerswithenv)
    * [`fn withEnvMixin(env)`](#fn-specsidecarcontainerswithenvmixin)
    * [`fn withImage(image)`](#fn-specsidecarcontainerswithimage)
    * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specsidecarcontainerswithimagepullpolicy)
    * [`fn withName(name)`](#fn-specsidecarcontainerswithname)
    * [`fn withVolumeMounts(volumeMounts)`](#fn-specsidecarcontainerswithvolumemounts)
    * [`fn withVolumeMountsMixin(volumeMounts)`](#fn-specsidecarcontainerswithvolumemountsmixin)
    * [`obj spec.sidecarContainers.env`](#obj-specsidecarcontainersenv)
      * [`fn withName(name)`](#fn-specsidecarcontainersenvwithname)
      * [`fn withValue(value)`](#fn-specsidecarcontainersenvwithvalue)
      * [`obj spec.sidecarContainers.env.valueFrom`](#obj-specsidecarcontainersenvvaluefrom)
        * [`obj spec.sidecarContainers.env.valueFrom.configMapKeyRef`](#obj-specsidecarcontainersenvvaluefromconfigmapkeyref)
          * [`fn withKey(key)`](#fn-specsidecarcontainersenvvaluefromconfigmapkeyrefwithkey)
          * [`fn withName(name)`](#fn-specsidecarcontainersenvvaluefromconfigmapkeyrefwithname)
        * [`obj spec.sidecarContainers.env.valueFrom.fieldRef`](#obj-specsidecarcontainersenvvaluefromfieldref)
          * [`fn withApiVersion(apiVersion)`](#fn-specsidecarcontainersenvvaluefromfieldrefwithapiversion)
          * [`fn withFieldPath(fieldPath)`](#fn-specsidecarcontainersenvvaluefromfieldrefwithfieldpath)
        * [`obj spec.sidecarContainers.env.valueFrom.secretKeyRef`](#obj-specsidecarcontainersenvvaluefromsecretkeyref)
          * [`fn withKey(key)`](#fn-specsidecarcontainersenvvaluefromsecretkeyrefwithkey)
          * [`fn withName(name)`](#fn-specsidecarcontainersenvvaluefromsecretkeyrefwithname)
    * [`obj spec.sidecarContainers.resources`](#obj-specsidecarcontainersresources)
      * [`fn withLimits(limits)`](#fn-specsidecarcontainersresourceswithlimits)
      * [`fn withLimitsMixin(limits)`](#fn-specsidecarcontainersresourceswithlimitsmixin)
      * [`fn withRequests(requests)`](#fn-specsidecarcontainersresourceswithrequests)
      * [`fn withRequestsMixin(requests)`](#fn-specsidecarcontainersresourceswithrequestsmixin)
    * [`obj spec.sidecarContainers.volumeMounts`](#obj-specsidecarcontainersvolumemounts)
      * [`fn withMountPath(mountPath)`](#fn-specsidecarcontainersvolumemountswithmountpath)
      * [`fn withName(name)`](#fn-specsidecarcontainersvolumemountswithname)
      * [`fn withReadOnly(readOnly)`](#fn-specsidecarcontainersvolumemountswithreadonly)
      * [`fn withSubPath(subPath)`](#fn-specsidecarcontainersvolumemountswithsubpath)
  * [`obj spec.startupProbe`](#obj-specstartupprobe)
    * [`fn withFailureThreshold(failureThreshold)`](#fn-specstartupprobewithfailurethreshold)
    * [`fn withInitialDelaySeconds(initialDelaySeconds)`](#fn-specstartupprobewithinitialdelayseconds)
    * [`fn withPeriodSeconds(periodSeconds)`](#fn-specstartupprobewithperiodseconds)
    * [`fn withSuccessThreshold(successThreshold)`](#fn-specstartupprobewithsuccessthreshold)
    * [`fn withTimeoutSeconds(timeoutSeconds)`](#fn-specstartupprobewithtimeoutseconds)
    * [`obj spec.startupProbe.exec`](#obj-specstartupprobeexec)
      * [`fn withCommand(command)`](#fn-specstartupprobeexecwithcommand)
      * [`fn withCommandMixin(command)`](#fn-specstartupprobeexecwithcommandmixin)
    * [`obj spec.startupProbe.httpGet`](#obj-specstartupprobehttpget)
      * [`fn withHost(host)`](#fn-specstartupprobehttpgetwithhost)
      * [`fn withPath(path)`](#fn-specstartupprobehttpgetwithpath)
      * [`fn withPort(port)`](#fn-specstartupprobehttpgetwithport)
      * [`fn withScheme(scheme)`](#fn-specstartupprobehttpgetwithscheme)
    * [`obj spec.startupProbe.tcpSocket`](#obj-specstartupprobetcpsocket)
      * [`fn withHost(host)`](#fn-specstartupprobetcpsocketwithhost)
      * [`fn withPort(port)`](#fn-specstartupprobetcpsocketwithport)
  * [`obj spec.storage`](#obj-specstorage)
    * [`fn withEphemeral(ephemeral)`](#fn-specstoragewithephemeral)
    * [`fn withResizeInUseVolumes(resizeInUseVolumes)`](#fn-specstoragewithresizeinusevolumes)
    * [`fn withSize(size)`](#fn-specstoragewithsize)
    * [`fn withStorageClassName(storageClassName)`](#fn-specstoragewithstorageclassname)
    * [`fn withWaitForVolumeResize(waitForVolumeResize)`](#fn-specstoragewithwaitforvolumeresize)
    * [`obj spec.storage.volumeClaimTemplate`](#obj-specstoragevolumeclaimtemplate)
      * [`fn withAccessModes(accessModes)`](#fn-specstoragevolumeclaimtemplatewithaccessmodes)
      * [`fn withAccessModesMixin(accessModes)`](#fn-specstoragevolumeclaimtemplatewithaccessmodesmixin)
      * [`fn withStorageClassName(storageClassName)`](#fn-specstoragevolumeclaimtemplatewithstorageclassname)
      * [`obj spec.storage.volumeClaimTemplate.metadata`](#obj-specstoragevolumeclaimtemplatemetadata)
        * [`fn withAnnotations(annotations)`](#fn-specstoragevolumeclaimtemplatemetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specstoragevolumeclaimtemplatemetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specstoragevolumeclaimtemplatemetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specstoragevolumeclaimtemplatemetadatawithlabelsmixin)
      * [`obj spec.storage.volumeClaimTemplate.resources`](#obj-specstoragevolumeclaimtemplateresources)
        * [`fn withLimits(limits)`](#fn-specstoragevolumeclaimtemplateresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specstoragevolumeclaimtemplateresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specstoragevolumeclaimtemplateresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specstoragevolumeclaimtemplateresourceswithrequestsmixin)
      * [`obj spec.storage.volumeClaimTemplate.selector`](#obj-specstoragevolumeclaimtemplateselector)
        * [`fn withMatchExpressions(matchExpressions)`](#fn-specstoragevolumeclaimtemplateselectorwithmatchexpressions)
        * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specstoragevolumeclaimtemplateselectorwithmatchexpressionsmixin)
        * [`fn withMatchLabels(matchLabels)`](#fn-specstoragevolumeclaimtemplateselectorwithmatchlabels)
        * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specstoragevolumeclaimtemplateselectorwithmatchlabelsmixin)
        * [`obj spec.storage.volumeClaimTemplate.selector.matchExpressions`](#obj-specstoragevolumeclaimtemplateselectormatchexpressions)
          * [`fn withKey(key)`](#fn-specstoragevolumeclaimtemplateselectormatchexpressionswithkey)
          * [`fn withOperator(operator)`](#fn-specstoragevolumeclaimtemplateselectormatchexpressionswithoperator)
          * [`fn withValues(values)`](#fn-specstoragevolumeclaimtemplateselectormatchexpressionswithvalues)
          * [`fn withValuesMixin(values)`](#fn-specstoragevolumeclaimtemplateselectormatchexpressionswithvaluesmixin)
  * [`obj spec.tls`](#obj-spectls)
    * [`fn withEnabled(enabled)`](#fn-spectlswithenabled)
    * [`fn withGaleraSSTEnabled(galeraSSTEnabled)`](#fn-spectlswithgalerasstenabled)
    * [`fn withRequired(required)`](#fn-spectlswithrequired)
    * [`obj spec.tls.clientCASecretRef`](#obj-spectlsclientcasecretref)
      * [`fn withName(name)`](#fn-spectlsclientcasecretrefwithname)
    * [`obj spec.tls.clientCertIssuerRef`](#obj-spectlsclientcertissuerref)
      * [`fn withGroup(group)`](#fn-spectlsclientcertissuerrefwithgroup)
      * [`fn withKind(kind)`](#fn-spectlsclientcertissuerrefwithkind)
      * [`fn withName(name)`](#fn-spectlsclientcertissuerrefwithname)
    * [`obj spec.tls.clientCertSecretRef`](#obj-spectlsclientcertsecretref)
      * [`fn withName(name)`](#fn-spectlsclientcertsecretrefwithname)
    * [`obj spec.tls.serverCASecretRef`](#obj-spectlsservercasecretref)
      * [`fn withName(name)`](#fn-spectlsservercasecretrefwithname)
    * [`obj spec.tls.serverCertIssuerRef`](#obj-spectlsservercertissuerref)
      * [`fn withGroup(group)`](#fn-spectlsservercertissuerrefwithgroup)
      * [`fn withKind(kind)`](#fn-spectlsservercertissuerrefwithkind)
      * [`fn withName(name)`](#fn-spectlsservercertissuerrefwithname)
    * [`obj spec.tls.serverCertSecretRef`](#obj-spectlsservercertsecretref)
      * [`fn withName(name)`](#fn-spectlsservercertsecretrefwithname)
  * [`obj spec.tolerations`](#obj-spectolerations)
    * [`fn withEffect(effect)`](#fn-spectolerationswitheffect)
    * [`fn withKey(key)`](#fn-spectolerationswithkey)
    * [`fn withOperator(operator)`](#fn-spectolerationswithoperator)
    * [`fn withTolerationSeconds(tolerationSeconds)`](#fn-spectolerationswithtolerationseconds)
    * [`fn withValue(value)`](#fn-spectolerationswithvalue)
  * [`obj spec.topologySpreadConstraints`](#obj-spectopologyspreadconstraints)
    * [`fn withMatchLabelKeys(matchLabelKeys)`](#fn-spectopologyspreadconstraintswithmatchlabelkeys)
    * [`fn withMatchLabelKeysMixin(matchLabelKeys)`](#fn-spectopologyspreadconstraintswithmatchlabelkeysmixin)
    * [`fn withMaxSkew(maxSkew)`](#fn-spectopologyspreadconstraintswithmaxskew)
    * [`fn withMinDomains(minDomains)`](#fn-spectopologyspreadconstraintswithmindomains)
    * [`fn withNodeAffinityPolicy(nodeAffinityPolicy)`](#fn-spectopologyspreadconstraintswithnodeaffinitypolicy)
    * [`fn withNodeTaintsPolicy(nodeTaintsPolicy)`](#fn-spectopologyspreadconstraintswithnodetaintspolicy)
    * [`fn withTopologyKey(topologyKey)`](#fn-spectopologyspreadconstraintswithtopologykey)
    * [`fn withWhenUnsatisfiable(whenUnsatisfiable)`](#fn-spectopologyspreadconstraintswithwhenunsatisfiable)
    * [`obj spec.topologySpreadConstraints.labelSelector`](#obj-spectopologyspreadconstraintslabelselector)
      * [`fn withMatchExpressions(matchExpressions)`](#fn-spectopologyspreadconstraintslabelselectorwithmatchexpressions)
      * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-spectopologyspreadconstraintslabelselectorwithmatchexpressionsmixin)
      * [`fn withMatchLabels(matchLabels)`](#fn-spectopologyspreadconstraintslabelselectorwithmatchlabels)
      * [`fn withMatchLabelsMixin(matchLabels)`](#fn-spectopologyspreadconstraintslabelselectorwithmatchlabelsmixin)
      * [`obj spec.topologySpreadConstraints.labelSelector.matchExpressions`](#obj-spectopologyspreadconstraintslabelselectormatchexpressions)
        * [`fn withKey(key)`](#fn-spectopologyspreadconstraintslabelselectormatchexpressionswithkey)
        * [`fn withOperator(operator)`](#fn-spectopologyspreadconstraintslabelselectormatchexpressionswithoperator)
        * [`fn withValues(values)`](#fn-spectopologyspreadconstraintslabelselectormatchexpressionswithvalues)
        * [`fn withValuesMixin(values)`](#fn-spectopologyspreadconstraintslabelselectormatchexpressionswithvaluesmixin)
  * [`obj spec.updateStrategy`](#obj-specupdatestrategy)
    * [`fn withAutoUpdateDataPlane(autoUpdateDataPlane)`](#fn-specupdatestrategywithautoupdatedataplane)
    * [`fn withType(type)`](#fn-specupdatestrategywithtype)
    * [`obj spec.updateStrategy.rollingUpdate`](#obj-specupdatestrategyrollingupdate)
      * [`fn withMaxUnavailable(maxUnavailable)`](#fn-specupdatestrategyrollingupdatewithmaxunavailable)
      * [`fn withPartition(partition)`](#fn-specupdatestrategyrollingupdatewithpartition)
  * [`obj spec.volumeMounts`](#obj-specvolumemounts)
    * [`fn withMountPath(mountPath)`](#fn-specvolumemountswithmountpath)
    * [`fn withName(name)`](#fn-specvolumemountswithname)
    * [`fn withReadOnly(readOnly)`](#fn-specvolumemountswithreadonly)
    * [`fn withSubPath(subPath)`](#fn-specvolumemountswithsubpath)
  * [`obj spec.volumes`](#obj-specvolumes)
    * [`fn withName(name)`](#fn-specvolumeswithname)
    * [`obj spec.volumes.configMap`](#obj-specvolumesconfigmap)
      * [`fn withDefaultMode(defaultMode)`](#fn-specvolumesconfigmapwithdefaultmode)
      * [`fn withName(name)`](#fn-specvolumesconfigmapwithname)
    * [`obj spec.volumes.csi`](#obj-specvolumescsi)
      * [`fn withDriver(driver)`](#fn-specvolumescsiwithdriver)
      * [`fn withFsType(fsType)`](#fn-specvolumescsiwithfstype)
      * [`fn withReadOnly(readOnly)`](#fn-specvolumescsiwithreadonly)
      * [`fn withVolumeAttributes(volumeAttributes)`](#fn-specvolumescsiwithvolumeattributes)
      * [`fn withVolumeAttributesMixin(volumeAttributes)`](#fn-specvolumescsiwithvolumeattributesmixin)
      * [`obj spec.volumes.csi.nodePublishSecretRef`](#obj-specvolumescsinodepublishsecretref)
        * [`fn withName(name)`](#fn-specvolumescsinodepublishsecretrefwithname)
    * [`obj spec.volumes.emptyDir`](#obj-specvolumesemptydir)
      * [`fn withMedium(medium)`](#fn-specvolumesemptydirwithmedium)
      * [`fn withSizeLimit(sizeLimit)`](#fn-specvolumesemptydirwithsizelimit)
    * [`obj spec.volumes.hostPath`](#obj-specvolumeshostpath)
      * [`fn withPath(path)`](#fn-specvolumeshostpathwithpath)
      * [`fn withType(type)`](#fn-specvolumeshostpathwithtype)
    * [`obj spec.volumes.nfs`](#obj-specvolumesnfs)
      * [`fn withPath(path)`](#fn-specvolumesnfswithpath)
      * [`fn withReadOnly(readOnly)`](#fn-specvolumesnfswithreadonly)
      * [`fn withServer(server)`](#fn-specvolumesnfswithserver)
    * [`obj spec.volumes.persistentVolumeClaim`](#obj-specvolumespersistentvolumeclaim)
      * [`fn withClaimName(claimName)`](#fn-specvolumespersistentvolumeclaimwithclaimname)
      * [`fn withReadOnly(readOnly)`](#fn-specvolumespersistentvolumeclaimwithreadonly)
    * [`obj spec.volumes.secret`](#obj-specvolumessecret)
      * [`fn withDefaultMode(defaultMode)`](#fn-specvolumessecretwithdefaultmode)
      * [`fn withSecretName(secretName)`](#fn-specvolumessecretwithsecretname)

## Fields

### fn new

```ts
new(name)
```

new returns an instance of MariaDB

## obj metadata

"ObjectMeta is metadata that all persisted resources must have, which includes all objects users must create."

### fn metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations is an unstructured key value map stored with a resource that may be set by external tools to store and retrieve arbitrary metadata. They are not queryable and should be preserved when modifying objects. More info: http://kubernetes.io/docs/user-guide/annotations"

### fn metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations is an unstructured key value map stored with a resource that may be set by external tools to store and retrieve arbitrary metadata. They are not queryable and should be preserved when modifying objects. More info: http://kubernetes.io/docs/user-guide/annotations"

**Note:** This function appends passed data to existing values

### fn metadata.withClusterName

```ts
withClusterName(clusterName)
```

"The name of the cluster which the object belongs to. This is used to distinguish resources with same name and namespace in different clusters. This field is not set anywhere right now and apiserver is going to ignore it if set in create or update request."

### fn metadata.withCreationTimestamp

```ts
withCreationTimestamp(creationTimestamp)
```

"Time is a wrapper around time.Time which supports correct marshaling to YAML and JSON.  Wrappers are provided for many of the factory methods that the time package offers."

### fn metadata.withDeletionGracePeriodSeconds

```ts
withDeletionGracePeriodSeconds(deletionGracePeriodSeconds)
```

"Number of seconds allowed for this object to gracefully terminate before it will be removed from the system. Only set when deletionTimestamp is also set. May only be shortened. Read-only."

### fn metadata.withDeletionTimestamp

```ts
withDeletionTimestamp(deletionTimestamp)
```

"Time is a wrapper around time.Time which supports correct marshaling to YAML and JSON.  Wrappers are provided for many of the factory methods that the time package offers."

### fn metadata.withFinalizers

```ts
withFinalizers(finalizers)
```

"Must be empty before the object is deleted from the registry. Each entry is an identifier for the responsible component that will remove the entry from the list. If the deletionTimestamp of the object is non-nil, entries in this list can only be removed. Finalizers may be processed and removed in any order.  Order is NOT enforced because it introduces significant risk of stuck finalizers. finalizers is a shared field, any actor with permission can reorder it. If the finalizer list is processed in order, then this can lead to a situation in which the component responsible for the first finalizer in the list is waiting for a signal (field value, external system, or other) produced by a component responsible for a finalizer later in the list, resulting in a deadlock. Without enforced ordering finalizers are free to order amongst themselves and are not vulnerable to ordering changes in the list."

### fn metadata.withFinalizersMixin

```ts
withFinalizersMixin(finalizers)
```

"Must be empty before the object is deleted from the registry. Each entry is an identifier for the responsible component that will remove the entry from the list. If the deletionTimestamp of the object is non-nil, entries in this list can only be removed. Finalizers may be processed and removed in any order.  Order is NOT enforced because it introduces significant risk of stuck finalizers. finalizers is a shared field, any actor with permission can reorder it. If the finalizer list is processed in order, then this can lead to a situation in which the component responsible for the first finalizer in the list is waiting for a signal (field value, external system, or other) produced by a component responsible for a finalizer later in the list, resulting in a deadlock. Without enforced ordering finalizers are free to order amongst themselves and are not vulnerable to ordering changes in the list."

**Note:** This function appends passed data to existing values

### fn metadata.withGenerateName

```ts
withGenerateName(generateName)
```

"GenerateName is an optional prefix, used by the server, to generate a unique name ONLY IF the Name field has not been provided. If this field is used, the name returned to the client will be different than the name passed. This value will also be combined with a unique suffix. The provided value has the same validation rules as the Name field, and may be truncated by the length of the suffix required to make the value unique on the server.\n\nIf this field is specified and the generated name exists, the server will NOT return a 409 - instead, it will either return 201 Created or 500 with Reason ServerTimeout indicating a unique name could not be found in the time allotted, and the client should retry (optionally after the time indicated in the Retry-After header).\n\nApplied only if Name is not specified. More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#idempotency"

### fn metadata.withGeneration

```ts
withGeneration(generation)
```

"A sequence number representing a specific generation of the desired state. Populated by the system. Read-only."

### fn metadata.withLabels

```ts
withLabels(labels)
```

"Map of string keys and values that can be used to organize and categorize (scope and select) objects. May match selectors of replication controllers and services. More info: http://kubernetes.io/docs/user-guide/labels"

### fn metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Map of string keys and values that can be used to organize and categorize (scope and select) objects. May match selectors of replication controllers and services. More info: http://kubernetes.io/docs/user-guide/labels"

**Note:** This function appends passed data to existing values

### fn metadata.withName

```ts
withName(name)
```

"Name must be unique within a namespace. Is required when creating resources, although some resources may allow a client to request the generation of an appropriate name automatically. Name is primarily intended for creation idempotence and configuration definition. Cannot be updated. More info: http://kubernetes.io/docs/user-guide/identifiers#names"

### fn metadata.withNamespace

```ts
withNamespace(namespace)
```

"Namespace defines the space within which each name must be unique. An empty namespace is equivalent to the \"default\" namespace, but \"default\" is the canonical representation. Not all objects are required to be scoped to a namespace - the value of this field for those objects will be empty.\n\nMust be a DNS_LABEL. Cannot be updated. More info: http://kubernetes.io/docs/user-guide/namespaces"

### fn metadata.withOwnerReferences

```ts
withOwnerReferences(ownerReferences)
```

"List of objects depended by this object. If ALL objects in the list have been deleted, this object will be garbage collected. If this object is managed by a controller, then an entry in this list will point to this controller, with the controller field set to true. There cannot be more than one managing controller."

### fn metadata.withOwnerReferencesMixin

```ts
withOwnerReferencesMixin(ownerReferences)
```

"List of objects depended by this object. If ALL objects in the list have been deleted, this object will be garbage collected. If this object is managed by a controller, then an entry in this list will point to this controller, with the controller field set to true. There cannot be more than one managing controller."

**Note:** This function appends passed data to existing values

### fn metadata.withResourceVersion

```ts
withResourceVersion(resourceVersion)
```

"An opaque value that represents the internal version of this object that can be used by clients to determine when objects have changed. May be used for optimistic concurrency, change detection, and the watch operation on a resource or set of resources. Clients must treat these values as opaque and passed unmodified back to the server. They may only be valid for a particular resource or set of resources.\n\nPopulated by the system. Read-only. Value must be treated as opaque by clients and . More info: https://git.k8s.io/community/contributors/devel/sig-architecture/api-conventions.md#concurrency-control-and-consistency"

### fn metadata.withSelfLink

```ts
withSelfLink(selfLink)
```

"SelfLink is a URL representing this object. Populated by the system. Read-only.\n\nDEPRECATED Kubernetes will stop propagating this field in 1.20 release and the field is planned to be removed in 1.21 release."

### fn metadata.withUid

```ts
withUid(uid)
```

"UID is the unique in time and space value for this object. It is typically generated by the server on successful creation of a resource and is not allowed to change on PUT operations.\n\nPopulated by the system. Read-only. More info: http://kubernetes.io/docs/user-guide/identifiers#uids"

## obj spec

"MariaDBSpec defines the desired state of MariaDB"

### fn spec.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.withCommand

```ts
withCommand(command)
```

"Command to be used in the Container."

### fn spec.withCommandMixin

```ts
withCommandMixin(command)
```

"Command to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.withDatabase

```ts
withDatabase(database)
```

"Database is the name of the initial Database."

### fn spec.withEnv

```ts
withEnv(env)
```

"Env represents the environment variables to be injected in a container."

### fn spec.withEnvFrom

```ts
withEnvFrom(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.withEnvFromMixin

```ts
withEnvFromMixin(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

**Note:** This function appends passed data to existing values

### fn spec.withEnvMixin

```ts
withEnvMixin(env)
```

"Env represents the environment variables to be injected in a container."

**Note:** This function appends passed data to existing values

### fn spec.withImage

```ts
withImage(image)
```

"Image name to be used by the MariaDB instances. The supported format is `<image>:<tag>`.\nOnly MariaDB official images are supported."

### fn spec.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.withImagePullSecrets

```ts
withImagePullSecrets(imagePullSecrets)
```

"ImagePullSecrets is the list of pull Secrets to be used to pull the image."

### fn spec.withImagePullSecretsMixin

```ts
withImagePullSecretsMixin(imagePullSecrets)
```

"ImagePullSecrets is the list of pull Secrets to be used to pull the image."

**Note:** This function appends passed data to existing values

### fn spec.withInitContainers

```ts
withInitContainers(initContainers)
```

"InitContainers to be used in the Pod."

### fn spec.withInitContainersMixin

```ts
withInitContainersMixin(initContainers)
```

"InitContainers to be used in the Pod."

**Note:** This function appends passed data to existing values

### fn spec.withMyCnf

```ts
withMyCnf(myCnf)
```

"MyCnf allows to specify the my.cnf file mounted by Mariadb.\nUpdating this field will trigger an update to the Mariadb resource."

### fn spec.withNodeSelector

```ts
withNodeSelector(nodeSelector)
```

"NodeSelector to be used in the Pod."

### fn spec.withNodeSelectorMixin

```ts
withNodeSelectorMixin(nodeSelector)
```

"NodeSelector to be used in the Pod."

**Note:** This function appends passed data to existing values

### fn spec.withPort

```ts
withPort(port)
```

"Port where the instances will be listening for connections."

### fn spec.withPriorityClassName

```ts
withPriorityClassName(priorityClassName)
```

"PriorityClassName to be used in the Pod."

### fn spec.withReplicas

```ts
withReplicas(replicas)
```

"Replicas indicates the number of desired instances."

### fn spec.withReplicasAllowEvenNumber

```ts
withReplicasAllowEvenNumber(replicasAllowEvenNumber)
```

"disables the validation check for an odd number of replicas."

### fn spec.withRootEmptyPassword

```ts
withRootEmptyPassword(rootEmptyPassword)
```

"RootEmptyPassword indicates if the root password should be empty. Don't use this feature in production, it is only intended for development and test environments."

### fn spec.withServiceAccountName

```ts
withServiceAccountName(serviceAccountName)
```

"ServiceAccountName is the name of the ServiceAccount to be used by the Pods."

### fn spec.withServicePorts

```ts
withServicePorts(servicePorts)
```

"ServicePorts is the list of additional named ports to be added to the Services created by the operator."

### fn spec.withServicePortsMixin

```ts
withServicePortsMixin(servicePorts)
```

"ServicePorts is the list of additional named ports to be added to the Services created by the operator."

**Note:** This function appends passed data to existing values

### fn spec.withSidecarContainers

```ts
withSidecarContainers(sidecarContainers)
```

"SidecarContainers to be used in the Pod."

### fn spec.withSidecarContainersMixin

```ts
withSidecarContainersMixin(sidecarContainers)
```

"SidecarContainers to be used in the Pod."

**Note:** This function appends passed data to existing values

### fn spec.withSuspend

```ts
withSuspend(suspend)
```

"Suspend indicates whether the current resource should be suspended or not.\nThis can be useful for maintenance, as disabling the reconciliation prevents the operator from interfering with user operations during maintenance activities."

### fn spec.withTimeZone

```ts
withTimeZone(timeZone)
```

"TimeZone sets the default timezone. If not provided, it defaults to SYSTEM and the timezone data is not loaded."

### fn spec.withTolerations

```ts
withTolerations(tolerations)
```

"Tolerations to be used in the Pod."

### fn spec.withTolerationsMixin

```ts
withTolerationsMixin(tolerations)
```

"Tolerations to be used in the Pod."

**Note:** This function appends passed data to existing values

### fn spec.withTopologySpreadConstraints

```ts
withTopologySpreadConstraints(topologySpreadConstraints)
```

"TopologySpreadConstraints to be used in the Pod."

### fn spec.withTopologySpreadConstraintsMixin

```ts
withTopologySpreadConstraintsMixin(topologySpreadConstraints)
```

"TopologySpreadConstraints to be used in the Pod."

**Note:** This function appends passed data to existing values

### fn spec.withUsername

```ts
withUsername(username)
```

"Username is the initial username to be created by the operator once MariaDB is ready.\nThe initial User will have ALL PRIVILEGES in the initial Database."

### fn spec.withVolumeMounts

```ts
withVolumeMounts(volumeMounts)
```

"VolumeMounts to be used in the Container."

### fn spec.withVolumeMountsMixin

```ts
withVolumeMountsMixin(volumeMounts)
```

"VolumeMounts to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.withVolumes

```ts
withVolumes(volumes)
```

"Volumes to be used in the Pod."

### fn spec.withVolumesMixin

```ts
withVolumesMixin(volumes)
```

"Volumes to be used in the Pod."

**Note:** This function appends passed data to existing values

## obj spec.affinity

"Affinity to be used in the Pod."

### fn spec.affinity.withAntiAffinityEnabled

```ts
withAntiAffinityEnabled(antiAffinityEnabled)
```

"AntiAffinityEnabled configures PodAntiAffinity so each Pod is scheduled in a different Node, enabling HA.\nMake sure you have at least as many Nodes available as the replicas to not end up with unscheduled Pods."

## obj spec.affinity.nodeAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeaffinity-v1-core"

### fn spec.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselectorterm-v1-core"

### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions



### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields



### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withKey

```ts
withKey(key)
```



### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValues

```ts
withValues(values)
```



### fn spec.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselector-v1-core"

### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTerms

```ts
withNodeSelectorTerms(nodeSelectorTerms)
```



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTermsMixin

```ts
withNodeSelectorTermsMixin(nodeSelectorTerms)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withKey

```ts
withKey(key)
```



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValues

```ts
withValues(values)
```



### fn spec.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.podAntiAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podantiaffinity-v1-core."

### fn spec.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

### fn spec.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecution

```ts
withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podaffinityterm-v1-core."

### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions



### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution



### fn spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions



### fn spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom

"BootstrapFrom defines a source to bootstrap from."

### fn spec.bootstrapFrom.withBackupContentType

```ts
withBackupContentType(backupContentType)
```

"BackupContentType is the backup content type available in the source to bootstrap from.\nIt is inferred based on the BackupRef and VolumeSnapshotRef fields. If inference is not possible, it defaults to Logical.\nSet this field explicitly when using physical backups from S3 or Volume sources."

### fn spec.bootstrapFrom.withTargetRecoveryTime

```ts
withTargetRecoveryTime(targetRecoveryTime)
```

"TargetRecoveryTime is a RFC3339 (1970-01-01T00:00:00Z) date and time that defines the point in time recovery objective.\nIt is used to determine the closest restoration source in time."

## obj spec.bootstrapFrom.backupRef

"BackupRef is reference to a backup object. If the Kind is not specified, a logical Backup is assumed.\nThis field takes precedence over S3 and Volume sources."

### fn spec.bootstrapFrom.backupRef.withKind

```ts
withKind(kind)
```

"Kind of the referent."

### fn spec.bootstrapFrom.backupRef.withName

```ts
withName(name)
```

"Name of the referent."

## obj spec.bootstrapFrom.restoreJob

"RestoreJob defines additional properties for the Job used to perform the restoration."

### fn spec.bootstrapFrom.restoreJob.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.bootstrapFrom.restoreJob.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.restoreJob.withNodeSelector

```ts
withNodeSelector(nodeSelector)
```

"NodeSelector to be used in the Pod."

### fn spec.bootstrapFrom.restoreJob.withNodeSelectorMixin

```ts
withNodeSelectorMixin(nodeSelector)
```

"NodeSelector to be used in the Pod."

**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.restoreJob.withTolerations

```ts
withTolerations(tolerations)
```

"Tolerations to be used in the Pod."

### fn spec.bootstrapFrom.restoreJob.withTolerationsMixin

```ts
withTolerationsMixin(tolerations)
```

"Tolerations to be used in the Pod."

**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity

"Affinity to be used in the Pod."

### fn spec.bootstrapFrom.restoreJob.affinity.withAntiAffinityEnabled

```ts
withAntiAffinityEnabled(antiAffinityEnabled)
```

"AntiAffinityEnabled configures PodAntiAffinity so each Pod is scheduled in a different Node, enabling HA.\nMake sure you have at least as many Nodes available as the replicas to not end up with unscheduled Pods."

## obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeaffinity-v1-core"

### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselectorterm-v1-core"

### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValues

```ts
withValues(values)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselector-v1-core"

### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTerms

```ts
withNodeSelectorTerms(nodeSelectorTerms)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTermsMixin

```ts
withNodeSelectorTermsMixin(nodeSelectorTerms)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValues

```ts
withValues(values)
```



### fn spec.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podantiaffinity-v1-core."

### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecution

```ts
withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podaffinityterm-v1-core."

### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.metadata

"Metadata defines additional metadata for the bootstrap Jobs."

### fn spec.bootstrapFrom.restoreJob.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.bootstrapFrom.restoreJob.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.restoreJob.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.bootstrapFrom.restoreJob.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.resources

"Resources describes the compute resource requirements."

### fn spec.bootstrapFrom.restoreJob.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.bootstrapFrom.restoreJob.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.restoreJob.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.bootstrapFrom.restoreJob.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.restoreJob.tolerations

"Tolerations to be used in the Pod."

### fn spec.bootstrapFrom.restoreJob.tolerations.withEffect

```ts
withEffect(effect)
```

"Effect indicates the taint effect to match. Empty means match all taint effects.\nWhen specified, allowed values are NoSchedule, PreferNoSchedule and NoExecute."

### fn spec.bootstrapFrom.restoreJob.tolerations.withKey

```ts
withKey(key)
```

"Key is the taint key that the toleration applies to. Empty means match all taint keys.\nIf the key is empty, operator must be Exists; this combination means to match all values and all keys."

### fn spec.bootstrapFrom.restoreJob.tolerations.withOperator

```ts
withOperator(operator)
```

"Operator represents a key's relationship to the value.\nValid operators are Exists and Equal. Defaults to Equal.\nExists is equivalent to wildcard for value, so that a pod can\ntolerate all taints of a particular category."

### fn spec.bootstrapFrom.restoreJob.tolerations.withTolerationSeconds

```ts
withTolerationSeconds(tolerationSeconds)
```

"TolerationSeconds represents the period of time the toleration (which must be\nof effect NoExecute, otherwise this field is ignored) tolerates the taint. By default,\nit is not set, which means tolerate the taint forever (do not evict). Zero and\nnegative values will be treated as 0 (evict immediately) by the system."

### fn spec.bootstrapFrom.restoreJob.tolerations.withValue

```ts
withValue(value)
```

"Value is the taint value the toleration matches to.\nIf the operator is Exists, the value should be empty, otherwise just a regular string."

## obj spec.bootstrapFrom.s3

"S3 defines the configuration to restore backups from a S3 compatible storage.\nThis field takes precedence over the Volume source."

### fn spec.bootstrapFrom.s3.withBucket

```ts
withBucket(bucket)
```

"Bucket is the name Name of the bucket to store backups."

### fn spec.bootstrapFrom.s3.withEndpoint

```ts
withEndpoint(endpoint)
```

"Endpoint is the S3 API endpoint without scheme."

### fn spec.bootstrapFrom.s3.withPrefix

```ts
withPrefix(prefix)
```

"Prefix indicates a folder/subfolder in the bucket. For example: mariadb/ or mariadb/backups. A trailing slash '/' is added if not provided."

### fn spec.bootstrapFrom.s3.withRegion

```ts
withRegion(region)
```

"Region is the S3 region name to use."

## obj spec.bootstrapFrom.s3.accessKeyIdSecretKeyRef

"AccessKeyIdSecretKeyRef is a reference to a Secret key containing the S3 access key id."

### fn spec.bootstrapFrom.s3.accessKeyIdSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.s3.accessKeyIdSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.bootstrapFrom.s3.secretAccessKeySecretKeyRef

"AccessKeyIdSecretKeyRef is a reference to a Secret key containing the S3 secret key."

### fn spec.bootstrapFrom.s3.secretAccessKeySecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.s3.secretAccessKeySecretKeyRef.withName

```ts
withName(name)
```



## obj spec.bootstrapFrom.s3.sessionTokenSecretKeyRef

"SessionTokenSecretKeyRef is a reference to a Secret key containing the S3 session token."

### fn spec.bootstrapFrom.s3.sessionTokenSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.s3.sessionTokenSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.bootstrapFrom.s3.tls

"TLS provides the configuration required to establish TLS connections with S3."

### fn spec.bootstrapFrom.s3.tls.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable TLS."

## obj spec.bootstrapFrom.s3.tls.caSecretKeyRef

"CASecretKeyRef is a reference to a Secret key containing a CA bundle in PEM format used to establish TLS connections with S3.\nBy default, the system trust chain will be used, but you can use this field to add more CAs to the bundle."

### fn spec.bootstrapFrom.s3.tls.caSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.bootstrapFrom.s3.tls.caSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.bootstrapFrom.stagingStorage

"StagingStorage defines the temporary storage used to keep external backups (i.e. S3) while they are being processed.\nIt defaults to an emptyDir volume, meaning that the backups will be temporarily stored in the node where the Job is scheduled."

## obj spec.bootstrapFrom.stagingStorage.persistentVolumeClaim

"PersistentVolumeClaim is a Kubernetes PVC specification."

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.withAccessModes

```ts
withAccessModes(accessModes)
```



### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.withAccessModesMixin

```ts
withAccessModesMixin(accessModes)
```



**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.withStorageClassName

```ts
withStorageClassName(storageClassName)
```



## obj spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.resources

"VolumeResourceRequirements describes the storage resource requirements for a volume."

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.resources.withLimits

```ts
withLimits(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.resources.withRequests

```ts
withRequests(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector

"A label selector is a label query over a set of resources. The result of matchLabels and\nmatchExpressions are ANDed. An empty label selector matches all objects. A null\nlabel selector matches no objects."

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

**Note:** This function appends passed data to existing values

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.matchExpressions

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.matchExpressions.withKey

```ts
withKey(key)
```

"key is the label key that the selector applies to."

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"operator represents a key's relationship to a set of values.\nValid operators are In, NotIn, Exists and DoesNotExist."

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.matchExpressions.withValues

```ts
withValues(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

### fn spec.bootstrapFrom.stagingStorage.persistentVolumeClaim.selector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.stagingStorage.volume

"Volume is a Kubernetes volume specification."

## obj spec.bootstrapFrom.stagingStorage.volume.csi

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#csivolumesource-v1-core."

### fn spec.bootstrapFrom.stagingStorage.volume.csi.withDriver

```ts
withDriver(driver)
```



### fn spec.bootstrapFrom.stagingStorage.volume.csi.withFsType

```ts
withFsType(fsType)
```



### fn spec.bootstrapFrom.stagingStorage.volume.csi.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.bootstrapFrom.stagingStorage.volume.csi.withVolumeAttributes

```ts
withVolumeAttributes(volumeAttributes)
```



### fn spec.bootstrapFrom.stagingStorage.volume.csi.withVolumeAttributesMixin

```ts
withVolumeAttributesMixin(volumeAttributes)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.stagingStorage.volume.csi.nodePublishSecretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.bootstrapFrom.stagingStorage.volume.csi.nodePublishSecretRef.withName

```ts
withName(name)
```



## obj spec.bootstrapFrom.stagingStorage.volume.emptyDir

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#emptydirvolumesource-v1-core."

### fn spec.bootstrapFrom.stagingStorage.volume.emptyDir.withMedium

```ts
withMedium(medium)
```

"StorageMedium defines ways that storage can be allocated to a volume."

### fn spec.bootstrapFrom.stagingStorage.volume.emptyDir.withSizeLimit

```ts
withSizeLimit(sizeLimit)
```



## obj spec.bootstrapFrom.stagingStorage.volume.hostPath

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#hostpathvolumesource-v1-core"

### fn spec.bootstrapFrom.stagingStorage.volume.hostPath.withPath

```ts
withPath(path)
```



### fn spec.bootstrapFrom.stagingStorage.volume.hostPath.withType

```ts
withType(type)
```



## obj spec.bootstrapFrom.stagingStorage.volume.nfs

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nfsvolumesource-v1-core."

### fn spec.bootstrapFrom.stagingStorage.volume.nfs.withPath

```ts
withPath(path)
```



### fn spec.bootstrapFrom.stagingStorage.volume.nfs.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.bootstrapFrom.stagingStorage.volume.nfs.withServer

```ts
withServer(server)
```



## obj spec.bootstrapFrom.stagingStorage.volume.persistentVolumeClaim

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#persistentvolumeclaimvolumesource-v1-core."

### fn spec.bootstrapFrom.stagingStorage.volume.persistentVolumeClaim.withClaimName

```ts
withClaimName(claimName)
```



### fn spec.bootstrapFrom.stagingStorage.volume.persistentVolumeClaim.withReadOnly

```ts
withReadOnly(readOnly)
```



## obj spec.bootstrapFrom.volume

"Volume is a Kubernetes Volume object that contains a backup."

## obj spec.bootstrapFrom.volume.csi

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#csivolumesource-v1-core."

### fn spec.bootstrapFrom.volume.csi.withDriver

```ts
withDriver(driver)
```



### fn spec.bootstrapFrom.volume.csi.withFsType

```ts
withFsType(fsType)
```



### fn spec.bootstrapFrom.volume.csi.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.bootstrapFrom.volume.csi.withVolumeAttributes

```ts
withVolumeAttributes(volumeAttributes)
```



### fn spec.bootstrapFrom.volume.csi.withVolumeAttributesMixin

```ts
withVolumeAttributesMixin(volumeAttributes)
```



**Note:** This function appends passed data to existing values

## obj spec.bootstrapFrom.volume.csi.nodePublishSecretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.bootstrapFrom.volume.csi.nodePublishSecretRef.withName

```ts
withName(name)
```



## obj spec.bootstrapFrom.volume.emptyDir

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#emptydirvolumesource-v1-core."

### fn spec.bootstrapFrom.volume.emptyDir.withMedium

```ts
withMedium(medium)
```

"StorageMedium defines ways that storage can be allocated to a volume."

### fn spec.bootstrapFrom.volume.emptyDir.withSizeLimit

```ts
withSizeLimit(sizeLimit)
```



## obj spec.bootstrapFrom.volume.hostPath

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#hostpathvolumesource-v1-core"

### fn spec.bootstrapFrom.volume.hostPath.withPath

```ts
withPath(path)
```



### fn spec.bootstrapFrom.volume.hostPath.withType

```ts
withType(type)
```



## obj spec.bootstrapFrom.volume.nfs

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nfsvolumesource-v1-core."

### fn spec.bootstrapFrom.volume.nfs.withPath

```ts
withPath(path)
```



### fn spec.bootstrapFrom.volume.nfs.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.bootstrapFrom.volume.nfs.withServer

```ts
withServer(server)
```



## obj spec.bootstrapFrom.volume.persistentVolumeClaim

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#persistentvolumeclaimvolumesource-v1-core."

### fn spec.bootstrapFrom.volume.persistentVolumeClaim.withClaimName

```ts
withClaimName(claimName)
```



### fn spec.bootstrapFrom.volume.persistentVolumeClaim.withReadOnly

```ts
withReadOnly(readOnly)
```



## obj spec.bootstrapFrom.volumeSnapshotRef

"VolumeSnapshotRef is a reference to a VolumeSnapshot object.\nThis field takes precedence over S3 and Volume sources."

### fn spec.bootstrapFrom.volumeSnapshotRef.withName

```ts
withName(name)
```



## obj spec.connection

"Connection defines a template to configure the general Connection object.\nThis Connection provides the initial User access to the initial Database.\nIt will make use of the Service to route network traffic to all Pods."

### fn spec.connection.withParams

```ts
withParams(params)
```

"Params to be used in the Connection."

### fn spec.connection.withParamsMixin

```ts
withParamsMixin(params)
```

"Params to be used in the Connection."

**Note:** This function appends passed data to existing values

### fn spec.connection.withPort

```ts
withPort(port)
```

"Port to connect to. If not provided, it defaults to the MariaDB port or to the first MaxScale listener."

### fn spec.connection.withSecretName

```ts
withSecretName(secretName)
```

"SecretName to be used in the Connection."

### fn spec.connection.withServiceName

```ts
withServiceName(serviceName)
```

"ServiceName to be used in the Connection."

## obj spec.connection.healthCheck

"HealthCheck to be used in the Connection."

### fn spec.connection.healthCheck.withInterval

```ts
withInterval(interval)
```

"Interval used to perform health checks."

### fn spec.connection.healthCheck.withRetryInterval

```ts
withRetryInterval(retryInterval)
```

"RetryInterval is the interval used to perform health check retries."

## obj spec.connection.secretTemplate

"SecretTemplate to be used in the Connection."

### fn spec.connection.secretTemplate.withDatabaseKey

```ts
withDatabaseKey(databaseKey)
```

"DatabaseKey to be used in the Secret."

### fn spec.connection.secretTemplate.withFormat

```ts
withFormat(format)
```

"Format to be used in the Secret."

### fn spec.connection.secretTemplate.withHostKey

```ts
withHostKey(hostKey)
```

"HostKey to be used in the Secret."

### fn spec.connection.secretTemplate.withKey

```ts
withKey(key)
```

"Key to be used in the Secret."

### fn spec.connection.secretTemplate.withPasswordKey

```ts
withPasswordKey(passwordKey)
```

"PasswordKey to be used in the Secret."

### fn spec.connection.secretTemplate.withPortKey

```ts
withPortKey(portKey)
```

"PortKey to be used in the Secret."

### fn spec.connection.secretTemplate.withUsernameKey

```ts
withUsernameKey(usernameKey)
```

"UsernameKey to be used in the Secret."

## obj spec.connection.secretTemplate.metadata

"Metadata to be added to the Secret object."

### fn spec.connection.secretTemplate.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.connection.secretTemplate.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.connection.secretTemplate.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.connection.secretTemplate.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.env

"Env represents the environment variables to be injected in a container."

### fn spec.env.withName

```ts
withName(name)
```

"Name of the environment variable. Must be a C_IDENTIFIER."

### fn spec.env.withValue

```ts
withValue(value)
```



## obj spec.env.valueFrom

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#envvarsource-v1-core."

## obj spec.env.valueFrom.configMapKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#configmapkeyselector-v1-core."

### fn spec.env.valueFrom.configMapKeyRef.withKey

```ts
withKey(key)
```



### fn spec.env.valueFrom.configMapKeyRef.withName

```ts
withName(name)
```



## obj spec.env.valueFrom.fieldRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#objectfieldselector-v1-core."

### fn spec.env.valueFrom.fieldRef.withApiVersion

```ts
withApiVersion(apiVersion)
```



### fn spec.env.valueFrom.fieldRef.withFieldPath

```ts
withFieldPath(fieldPath)
```



## obj spec.env.valueFrom.secretKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#secretkeyselector-v1-core."

### fn spec.env.valueFrom.secretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.env.valueFrom.secretKeyRef.withName

```ts
withName(name)
```



## obj spec.envFrom

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.envFrom.withPrefix

```ts
withPrefix(prefix)
```



## obj spec.envFrom.configMapRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.envFrom.configMapRef.withName

```ts
withName(name)
```



## obj spec.envFrom.secretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.envFrom.secretRef.withName

```ts
withName(name)
```



## obj spec.galera

"Replication configures high availability via Galera."

### fn spec.galera.withAvailableWhenDonor

```ts
withAvailableWhenDonor(availableWhenDonor)
```

"AvailableWhenDonor indicates whether a donor node should be responding to queries. It defaults to false."

### fn spec.galera.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable Galera."

### fn spec.galera.withGaleraLibPath

```ts
withGaleraLibPath(galeraLibPath)
```

"GaleraLibPath is a path inside the MariaDB image to the wsrep provider plugin. It is defaulted if not provided.\nMore info: https://galeracluster.com/library/documentation/mysql-wsrep-options.html#wsrep-provider."

### fn spec.galera.withProviderOptions

```ts
withProviderOptions(providerOptions)
```

"ProviderOptions is map of Galera configuration parameters.\nMore info: https://mariadb.com/kb/en/galera-cluster-system-variables/#wsrep_provider_options."

### fn spec.galera.withProviderOptionsMixin

```ts
withProviderOptionsMixin(providerOptions)
```

"ProviderOptions is map of Galera configuration parameters.\nMore info: https://mariadb.com/kb/en/galera-cluster-system-variables/#wsrep_provider_options."

**Note:** This function appends passed data to existing values

### fn spec.galera.withReplicaThreads

```ts
withReplicaThreads(replicaThreads)
```

"ReplicaThreads is the number of replica threads used to apply Galera write sets in parallel.\nMore info: https://mariadb.com/kb/en/galera-cluster-system-variables/#wsrep_slave_threads."

### fn spec.galera.withSst

```ts
withSst(sst)
```

"SST is the Snapshot State Transfer used when new Pods join the cluster.\nMore info: https://galeracluster.com/library/documentation/sst.html."

## obj spec.galera.agent

"Agent is a sidecar agent that co-operates with mariadb-operator."

### fn spec.galera.agent.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.galera.agent.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.galera.agent.withCommand

```ts
withCommand(command)
```

"Command to be used in the Container."

### fn spec.galera.agent.withCommandMixin

```ts
withCommandMixin(command)
```

"Command to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.galera.agent.withEnv

```ts
withEnv(env)
```

"Env represents the environment variables to be injected in a container."

### fn spec.galera.agent.withEnvFrom

```ts
withEnvFrom(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.galera.agent.withEnvFromMixin

```ts
withEnvFromMixin(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

**Note:** This function appends passed data to existing values

### fn spec.galera.agent.withEnvMixin

```ts
withEnvMixin(env)
```

"Env represents the environment variables to be injected in a container."

**Note:** This function appends passed data to existing values

### fn spec.galera.agent.withGracefulShutdownTimeout

```ts
withGracefulShutdownTimeout(gracefulShutdownTimeout)
```

"GracefulShutdownTimeout is the time we give to the agent container in order to gracefully terminate in-flight requests."

### fn spec.galera.agent.withImage

```ts
withImage(image)
```

"Image name to be used by the MariaDB instances. The supported format is `<image>:<tag>`."

### fn spec.galera.agent.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.galera.agent.withPort

```ts
withPort(port)
```

"Port where the agent will be listening for API connections."

### fn spec.galera.agent.withProbePort

```ts
withProbePort(probePort)
```

"Port where the agent will be listening for probe connections."

### fn spec.galera.agent.withVolumeMounts

```ts
withVolumeMounts(volumeMounts)
```

"VolumeMounts to be used in the Container."

### fn spec.galera.agent.withVolumeMountsMixin

```ts
withVolumeMountsMixin(volumeMounts)
```

"VolumeMounts to be used in the Container."

**Note:** This function appends passed data to existing values

## obj spec.galera.agent.basicAuth

"BasicAuth to be used by the agent container"

### fn spec.galera.agent.basicAuth.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable BasicAuth"

### fn spec.galera.agent.basicAuth.withUsername

```ts
withUsername(username)
```

"Username to be used for basic authentication"

## obj spec.galera.agent.basicAuth.passwordSecretKeyRef

"PasswordSecretKeyRef to be used for basic authentication"

### fn spec.galera.agent.basicAuth.passwordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.galera.agent.basicAuth.passwordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.galera.agent.basicAuth.passwordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.galera.agent.env

"Env represents the environment variables to be injected in a container."

### fn spec.galera.agent.env.withName

```ts
withName(name)
```

"Name of the environment variable. Must be a C_IDENTIFIER."

### fn spec.galera.agent.env.withValue

```ts
withValue(value)
```



## obj spec.galera.agent.env.valueFrom

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#envvarsource-v1-core."

## obj spec.galera.agent.env.valueFrom.configMapKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#configmapkeyselector-v1-core."

### fn spec.galera.agent.env.valueFrom.configMapKeyRef.withKey

```ts
withKey(key)
```



### fn spec.galera.agent.env.valueFrom.configMapKeyRef.withName

```ts
withName(name)
```



## obj spec.galera.agent.env.valueFrom.fieldRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#objectfieldselector-v1-core."

### fn spec.galera.agent.env.valueFrom.fieldRef.withApiVersion

```ts
withApiVersion(apiVersion)
```



### fn spec.galera.agent.env.valueFrom.fieldRef.withFieldPath

```ts
withFieldPath(fieldPath)
```



## obj spec.galera.agent.env.valueFrom.secretKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#secretkeyselector-v1-core."

### fn spec.galera.agent.env.valueFrom.secretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.galera.agent.env.valueFrom.secretKeyRef.withName

```ts
withName(name)
```



## obj spec.galera.agent.envFrom

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.galera.agent.envFrom.withPrefix

```ts
withPrefix(prefix)
```



## obj spec.galera.agent.envFrom.configMapRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.galera.agent.envFrom.configMapRef.withName

```ts
withName(name)
```



## obj spec.galera.agent.envFrom.secretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.galera.agent.envFrom.secretRef.withName

```ts
withName(name)
```



## obj spec.galera.agent.kubernetesAuth

"KubernetesAuth to be used by the agent container"

### fn spec.galera.agent.kubernetesAuth.withAuthDelegatorRoleName

```ts
withAuthDelegatorRoleName(authDelegatorRoleName)
```

"AuthDelegatorRoleName is the name of the ClusterRoleBinding that is associated with the \"system:auth-delegator\" ClusterRole.\nIt is necessary for creating TokenReview objects in order for the agent to validate the service account token."

### fn spec.galera.agent.kubernetesAuth.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable KubernetesAuth"

## obj spec.galera.agent.livenessProbe

"LivenessProbe to be used in the Container."

### fn spec.galera.agent.livenessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.galera.agent.livenessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.galera.agent.livenessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.galera.agent.livenessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.galera.agent.livenessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.galera.agent.livenessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.galera.agent.livenessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.galera.agent.livenessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.galera.agent.livenessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.galera.agent.livenessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.galera.agent.livenessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.galera.agent.livenessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.galera.agent.livenessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.galera.agent.livenessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.galera.agent.livenessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.galera.agent.livenessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.galera.agent.readinessProbe

"ReadinessProbe to be used in the Container."

### fn spec.galera.agent.readinessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.galera.agent.readinessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.galera.agent.readinessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.galera.agent.readinessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.galera.agent.readinessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.galera.agent.readinessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.galera.agent.readinessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.galera.agent.readinessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.galera.agent.readinessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.galera.agent.readinessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.galera.agent.readinessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.galera.agent.readinessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.galera.agent.readinessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.galera.agent.readinessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.galera.agent.readinessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.galera.agent.readinessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.galera.agent.resources

"Resources describes the compute resource requirements."

### fn spec.galera.agent.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.galera.agent.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.galera.agent.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.galera.agent.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.galera.agent.securityContext

"SecurityContext holds security configuration that will be applied to a container."

### fn spec.galera.agent.securityContext.withAllowPrivilegeEscalation

```ts
withAllowPrivilegeEscalation(allowPrivilegeEscalation)
```



### fn spec.galera.agent.securityContext.withPrivileged

```ts
withPrivileged(privileged)
```



### fn spec.galera.agent.securityContext.withReadOnlyRootFilesystem

```ts
withReadOnlyRootFilesystem(readOnlyRootFilesystem)
```



### fn spec.galera.agent.securityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.galera.agent.securityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.galera.agent.securityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



## obj spec.galera.agent.securityContext.capabilities

"Adds and removes POSIX capabilities from running containers."

### fn spec.galera.agent.securityContext.capabilities.withAdd

```ts
withAdd(add)
```

"Added capabilities"

### fn spec.galera.agent.securityContext.capabilities.withAddMixin

```ts
withAddMixin(add)
```

"Added capabilities"

**Note:** This function appends passed data to existing values

### fn spec.galera.agent.securityContext.capabilities.withDrop

```ts
withDrop(drop)
```

"Removed capabilities"

### fn spec.galera.agent.securityContext.capabilities.withDropMixin

```ts
withDropMixin(drop)
```

"Removed capabilities"

**Note:** This function appends passed data to existing values

## obj spec.galera.agent.startupProbe

"StartupProbe to be used in the Container."

### fn spec.galera.agent.startupProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.galera.agent.startupProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.galera.agent.startupProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.galera.agent.startupProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.galera.agent.startupProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.galera.agent.startupProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.galera.agent.startupProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.galera.agent.startupProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.galera.agent.startupProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.galera.agent.startupProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.galera.agent.startupProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.galera.agent.startupProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.galera.agent.startupProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.galera.agent.startupProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.galera.agent.startupProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.galera.agent.startupProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.galera.agent.volumeMounts

"VolumeMounts to be used in the Container."

### fn spec.galera.agent.volumeMounts.withMountPath

```ts
withMountPath(mountPath)
```



### fn spec.galera.agent.volumeMounts.withName

```ts
withName(name)
```

"This must match the Name of a Volume."

### fn spec.galera.agent.volumeMounts.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.galera.agent.volumeMounts.withSubPath

```ts
withSubPath(subPath)
```



## obj spec.galera.config

"GaleraConfig defines storage options for the Galera configuration files."

### fn spec.galera.config.withReuseStorageVolume

```ts
withReuseStorageVolume(reuseStorageVolume)
```

"ReuseStorageVolume indicates that storage volume used by MariaDB should be reused to store the Galera configuration files.\nIt defaults to false, which implies that a dedicated volume for the Galera configuration files is provisioned."

## obj spec.galera.config.volumeClaimTemplate

"VolumeClaimTemplate is a template for the PVC that will contain the Galera configuration files shared between the InitContainer, Agent and MariaDB."

### fn spec.galera.config.volumeClaimTemplate.withAccessModes

```ts
withAccessModes(accessModes)
```



### fn spec.galera.config.volumeClaimTemplate.withAccessModesMixin

```ts
withAccessModesMixin(accessModes)
```



**Note:** This function appends passed data to existing values

### fn spec.galera.config.volumeClaimTemplate.withStorageClassName

```ts
withStorageClassName(storageClassName)
```



## obj spec.galera.config.volumeClaimTemplate.metadata

"Metadata to be added to the PVC metadata."

### fn spec.galera.config.volumeClaimTemplate.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.galera.config.volumeClaimTemplate.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.galera.config.volumeClaimTemplate.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.galera.config.volumeClaimTemplate.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.galera.config.volumeClaimTemplate.resources

"VolumeResourceRequirements describes the storage resource requirements for a volume."

### fn spec.galera.config.volumeClaimTemplate.resources.withLimits

```ts
withLimits(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.galera.config.volumeClaimTemplate.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

### fn spec.galera.config.volumeClaimTemplate.resources.withRequests

```ts
withRequests(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.galera.config.volumeClaimTemplate.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

## obj spec.galera.config.volumeClaimTemplate.selector

"A label selector is a label query over a set of resources. The result of matchLabels and\nmatchExpressions are ANDed. An empty label selector matches all objects. A null\nlabel selector matches no objects."

### fn spec.galera.config.volumeClaimTemplate.selector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.galera.config.volumeClaimTemplate.selector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

**Note:** This function appends passed data to existing values

### fn spec.galera.config.volumeClaimTemplate.selector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

### fn spec.galera.config.volumeClaimTemplate.selector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

**Note:** This function appends passed data to existing values

## obj spec.galera.config.volumeClaimTemplate.selector.matchExpressions

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.galera.config.volumeClaimTemplate.selector.matchExpressions.withKey

```ts
withKey(key)
```

"key is the label key that the selector applies to."

### fn spec.galera.config.volumeClaimTemplate.selector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"operator represents a key's relationship to a set of values.\nValid operators are In, NotIn, Exists and DoesNotExist."

### fn spec.galera.config.volumeClaimTemplate.selector.matchExpressions.withValues

```ts
withValues(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

### fn spec.galera.config.volumeClaimTemplate.selector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

**Note:** This function appends passed data to existing values

## obj spec.galera.initContainer

"InitContainer is an init container that runs in the MariaDB Pod and co-operates with mariadb-operator."

### fn spec.galera.initContainer.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.galera.initContainer.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.galera.initContainer.withCommand

```ts
withCommand(command)
```

"Command to be used in the Container."

### fn spec.galera.initContainer.withCommandMixin

```ts
withCommandMixin(command)
```

"Command to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.galera.initContainer.withEnv

```ts
withEnv(env)
```

"Env represents the environment variables to be injected in a container."

### fn spec.galera.initContainer.withEnvFrom

```ts
withEnvFrom(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.galera.initContainer.withEnvFromMixin

```ts
withEnvFromMixin(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

**Note:** This function appends passed data to existing values

### fn spec.galera.initContainer.withEnvMixin

```ts
withEnvMixin(env)
```

"Env represents the environment variables to be injected in a container."

**Note:** This function appends passed data to existing values

### fn spec.galera.initContainer.withImage

```ts
withImage(image)
```

"Image name to be used by the MariaDB instances. The supported format is `<image>:<tag>`."

### fn spec.galera.initContainer.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.galera.initContainer.withVolumeMounts

```ts
withVolumeMounts(volumeMounts)
```

"VolumeMounts to be used in the Container."

### fn spec.galera.initContainer.withVolumeMountsMixin

```ts
withVolumeMountsMixin(volumeMounts)
```

"VolumeMounts to be used in the Container."

**Note:** This function appends passed data to existing values

## obj spec.galera.initContainer.env

"Env represents the environment variables to be injected in a container."

### fn spec.galera.initContainer.env.withName

```ts
withName(name)
```

"Name of the environment variable. Must be a C_IDENTIFIER."

### fn spec.galera.initContainer.env.withValue

```ts
withValue(value)
```



## obj spec.galera.initContainer.env.valueFrom

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#envvarsource-v1-core."

## obj spec.galera.initContainer.env.valueFrom.configMapKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#configmapkeyselector-v1-core."

### fn spec.galera.initContainer.env.valueFrom.configMapKeyRef.withKey

```ts
withKey(key)
```



### fn spec.galera.initContainer.env.valueFrom.configMapKeyRef.withName

```ts
withName(name)
```



## obj spec.galera.initContainer.env.valueFrom.fieldRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#objectfieldselector-v1-core."

### fn spec.galera.initContainer.env.valueFrom.fieldRef.withApiVersion

```ts
withApiVersion(apiVersion)
```



### fn spec.galera.initContainer.env.valueFrom.fieldRef.withFieldPath

```ts
withFieldPath(fieldPath)
```



## obj spec.galera.initContainer.env.valueFrom.secretKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#secretkeyselector-v1-core."

### fn spec.galera.initContainer.env.valueFrom.secretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.galera.initContainer.env.valueFrom.secretKeyRef.withName

```ts
withName(name)
```



## obj spec.galera.initContainer.envFrom

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.galera.initContainer.envFrom.withPrefix

```ts
withPrefix(prefix)
```



## obj spec.galera.initContainer.envFrom.configMapRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.galera.initContainer.envFrom.configMapRef.withName

```ts
withName(name)
```



## obj spec.galera.initContainer.envFrom.secretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.galera.initContainer.envFrom.secretRef.withName

```ts
withName(name)
```



## obj spec.galera.initContainer.livenessProbe

"LivenessProbe to be used in the Container."

### fn spec.galera.initContainer.livenessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.galera.initContainer.livenessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.galera.initContainer.livenessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.galera.initContainer.livenessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.galera.initContainer.livenessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.galera.initContainer.livenessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.galera.initContainer.livenessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.galera.initContainer.livenessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.galera.initContainer.livenessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.galera.initContainer.livenessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.galera.initContainer.livenessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.galera.initContainer.livenessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.galera.initContainer.livenessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.galera.initContainer.livenessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.galera.initContainer.livenessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.galera.initContainer.livenessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.galera.initContainer.readinessProbe

"ReadinessProbe to be used in the Container."

### fn spec.galera.initContainer.readinessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.galera.initContainer.readinessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.galera.initContainer.readinessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.galera.initContainer.readinessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.galera.initContainer.readinessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.galera.initContainer.readinessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.galera.initContainer.readinessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.galera.initContainer.readinessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.galera.initContainer.readinessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.galera.initContainer.readinessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.galera.initContainer.readinessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.galera.initContainer.readinessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.galera.initContainer.readinessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.galera.initContainer.readinessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.galera.initContainer.readinessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.galera.initContainer.readinessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.galera.initContainer.resources

"Resources describes the compute resource requirements."

### fn spec.galera.initContainer.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.galera.initContainer.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.galera.initContainer.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.galera.initContainer.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.galera.initContainer.securityContext

"SecurityContext holds security configuration that will be applied to a container."

### fn spec.galera.initContainer.securityContext.withAllowPrivilegeEscalation

```ts
withAllowPrivilegeEscalation(allowPrivilegeEscalation)
```



### fn spec.galera.initContainer.securityContext.withPrivileged

```ts
withPrivileged(privileged)
```



### fn spec.galera.initContainer.securityContext.withReadOnlyRootFilesystem

```ts
withReadOnlyRootFilesystem(readOnlyRootFilesystem)
```



### fn spec.galera.initContainer.securityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.galera.initContainer.securityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.galera.initContainer.securityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



## obj spec.galera.initContainer.securityContext.capabilities

"Adds and removes POSIX capabilities from running containers."

### fn spec.galera.initContainer.securityContext.capabilities.withAdd

```ts
withAdd(add)
```

"Added capabilities"

### fn spec.galera.initContainer.securityContext.capabilities.withAddMixin

```ts
withAddMixin(add)
```

"Added capabilities"

**Note:** This function appends passed data to existing values

### fn spec.galera.initContainer.securityContext.capabilities.withDrop

```ts
withDrop(drop)
```

"Removed capabilities"

### fn spec.galera.initContainer.securityContext.capabilities.withDropMixin

```ts
withDropMixin(drop)
```

"Removed capabilities"

**Note:** This function appends passed data to existing values

## obj spec.galera.initContainer.startupProbe

"StartupProbe to be used in the Container."

### fn spec.galera.initContainer.startupProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.galera.initContainer.startupProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.galera.initContainer.startupProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.galera.initContainer.startupProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.galera.initContainer.startupProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.galera.initContainer.startupProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.galera.initContainer.startupProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.galera.initContainer.startupProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.galera.initContainer.startupProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.galera.initContainer.startupProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.galera.initContainer.startupProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.galera.initContainer.startupProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.galera.initContainer.startupProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.galera.initContainer.startupProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.galera.initContainer.startupProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.galera.initContainer.startupProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.galera.initContainer.volumeMounts

"VolumeMounts to be used in the Container."

### fn spec.galera.initContainer.volumeMounts.withMountPath

```ts
withMountPath(mountPath)
```



### fn spec.galera.initContainer.volumeMounts.withName

```ts
withName(name)
```

"This must match the Name of a Volume."

### fn spec.galera.initContainer.volumeMounts.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.galera.initContainer.volumeMounts.withSubPath

```ts
withSubPath(subPath)
```



## obj spec.galera.initJob

"InitJob defines a Job that co-operates with mariadb-operator by performing initialization tasks."

## obj spec.galera.initJob.metadata

"Metadata defines additional metadata for the Galera init Job."

### fn spec.galera.initJob.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.galera.initJob.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.galera.initJob.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.galera.initJob.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.galera.initJob.resources

"Resources describes the compute resource requirements."

### fn spec.galera.initJob.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.galera.initJob.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.galera.initJob.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.galera.initJob.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.galera.primary

"Primary is the Galera configuration for the primary node."

### fn spec.galera.primary.withAutoFailover

```ts
withAutoFailover(autoFailover)
```

"AutoFailover indicates whether the operator should automatically update PodIndex to perform an automatic primary failover."

### fn spec.galera.primary.withPodIndex

```ts
withPodIndex(podIndex)
```

"PodIndex is the StatefulSet index of the primary node. The user may change this field to perform a manual switchover."

## obj spec.galera.recovery

"GaleraRecovery is the recovery process performed by the operator whenever the Galera cluster is not healthy.\nMore info: https://galeracluster.com/library/documentation/crash-recovery.html."

### fn spec.galera.recovery.withClusterBootstrapTimeout

```ts
withClusterBootstrapTimeout(clusterBootstrapTimeout)
```

"ClusterBootstrapTimeout is the time limit for bootstrapping a cluster.\nOnce this timeout is reached, the Galera recovery state is reset and a new cluster bootstrap will be attempted."

### fn spec.galera.recovery.withClusterDownscaleTimeout

```ts
withClusterDownscaleTimeout(clusterDownscaleTimeout)
```

"ClusterDownscaleTimeout represents the maximum duration for downscaling the cluster's StatefulSet during the recovery process."

### fn spec.galera.recovery.withClusterHealthyTimeout

```ts
withClusterHealthyTimeout(clusterHealthyTimeout)
```

"ClusterHealthyTimeout represents the duration at which a Galera cluster, that consistently failed health checks,\nis considered unhealthy, and consequently the Galera recovery process will be initiated by the operator."

### fn spec.galera.recovery.withClusterMonitorInterval

```ts
withClusterMonitorInterval(clusterMonitorInterval)
```

"ClusterMonitorInterval represents the interval used to monitor the Galera cluster health."

### fn spec.galera.recovery.withClusterUpscaleTimeout

```ts
withClusterUpscaleTimeout(clusterUpscaleTimeout)
```

"ClusterUpscaleTimeout represents the maximum duration for upscaling the cluster's StatefulSet during the recovery process."

### fn spec.galera.recovery.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable GaleraRecovery."

### fn spec.galera.recovery.withForceClusterBootstrapInPod

```ts
withForceClusterBootstrapInPod(forceClusterBootstrapInPod)
```

"ForceClusterBootstrapInPod allows you to manually initiate the bootstrap process in a specific Pod.\nIMPORTANT: Use this option only in exceptional circumstances. Not selecting the Pod with the highest sequence number may result in data loss.\nIMPORTANT: Ensure you unset this field after completing the bootstrap to allow the operator to choose the appropriate Pod to bootstrap from in an event of cluster recovery."

### fn spec.galera.recovery.withMinClusterSize

```ts
withMinClusterSize(minClusterSize)
```

"MinClusterSize is the minimum number of replicas to consider the cluster healthy. It can be either a number of replicas (1) or a percentage (50%).\nIf Galera consistently reports less replicas than this value for the given 'ClusterHealthyTimeout' interval, a cluster recovery is iniated.\nIt defaults to '1' replica, and it is highly recommendeded to keep this value at '1' in most cases.\nIf set to more than one replica, the cluster recovery process may restart the healthy replicas as well."

### fn spec.galera.recovery.withPodRecoveryTimeout

```ts
withPodRecoveryTimeout(podRecoveryTimeout)
```

"PodRecoveryTimeout is the time limit for recevorying the sequence of a Pod during the cluster recovery."

### fn spec.galera.recovery.withPodSyncTimeout

```ts
withPodSyncTimeout(podSyncTimeout)
```

"PodSyncTimeout is the time limit for a Pod to join the cluster after having performed a cluster bootstrap during the cluster recovery."

## obj spec.galera.recovery.job

"Job defines a Job that co-operates with mariadb-operator by performing the Galera cluster recovery ."

### fn spec.galera.recovery.job.withPodAffinity

```ts
withPodAffinity(podAffinity)
```

"PodAffinity indicates whether the recovery Jobs should run in the same Node as the MariaDB Pods. It defaults to true."

## obj spec.galera.recovery.job.metadata

"Metadata defines additional metadata for the Galera recovery Jobs."

### fn spec.galera.recovery.job.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.galera.recovery.job.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.galera.recovery.job.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.galera.recovery.job.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.galera.recovery.job.resources

"Resources describes the compute resource requirements."

### fn spec.galera.recovery.job.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.galera.recovery.job.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.galera.recovery.job.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.galera.recovery.job.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.imagePullSecrets

"ImagePullSecrets is the list of pull Secrets to be used to pull the image."

### fn spec.imagePullSecrets.withName

```ts
withName(name)
```



## obj spec.inheritMetadata

"InheritMetadata defines the metadata to be inherited by children resources."

### fn spec.inheritMetadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.inheritMetadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.inheritMetadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.inheritMetadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.initContainers

"InitContainers to be used in the Pod."

### fn spec.initContainers.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.initContainers.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.initContainers.withCommand

```ts
withCommand(command)
```

"Command to be used in the Container."

### fn spec.initContainers.withCommandMixin

```ts
withCommandMixin(command)
```

"Command to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.initContainers.withEnv

```ts
withEnv(env)
```

"Env represents the environment variables to be injected in a container."

### fn spec.initContainers.withEnvMixin

```ts
withEnvMixin(env)
```

"Env represents the environment variables to be injected in a container."

**Note:** This function appends passed data to existing values

### fn spec.initContainers.withImage

```ts
withImage(image)
```

"Image name to be used by the container. The supported format is `<image>:<tag>`."

### fn spec.initContainers.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.initContainers.withName

```ts
withName(name)
```

"Name to be given to the container."

### fn spec.initContainers.withVolumeMounts

```ts
withVolumeMounts(volumeMounts)
```

"VolumeMounts to be used in the Container."

### fn spec.initContainers.withVolumeMountsMixin

```ts
withVolumeMountsMixin(volumeMounts)
```

"VolumeMounts to be used in the Container."

**Note:** This function appends passed data to existing values

## obj spec.initContainers.env

"Env represents the environment variables to be injected in a container."

### fn spec.initContainers.env.withName

```ts
withName(name)
```

"Name of the environment variable. Must be a C_IDENTIFIER."

### fn spec.initContainers.env.withValue

```ts
withValue(value)
```



## obj spec.initContainers.env.valueFrom

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#envvarsource-v1-core."

## obj spec.initContainers.env.valueFrom.configMapKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#configmapkeyselector-v1-core."

### fn spec.initContainers.env.valueFrom.configMapKeyRef.withKey

```ts
withKey(key)
```



### fn spec.initContainers.env.valueFrom.configMapKeyRef.withName

```ts
withName(name)
```



## obj spec.initContainers.env.valueFrom.fieldRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#objectfieldselector-v1-core."

### fn spec.initContainers.env.valueFrom.fieldRef.withApiVersion

```ts
withApiVersion(apiVersion)
```



### fn spec.initContainers.env.valueFrom.fieldRef.withFieldPath

```ts
withFieldPath(fieldPath)
```



## obj spec.initContainers.env.valueFrom.secretKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#secretkeyselector-v1-core."

### fn spec.initContainers.env.valueFrom.secretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.initContainers.env.valueFrom.secretKeyRef.withName

```ts
withName(name)
```



## obj spec.initContainers.resources

"Resources describes the compute resource requirements."

### fn spec.initContainers.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.initContainers.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.initContainers.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.initContainers.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.initContainers.volumeMounts

"VolumeMounts to be used in the Container."

### fn spec.initContainers.volumeMounts.withMountPath

```ts
withMountPath(mountPath)
```



### fn spec.initContainers.volumeMounts.withName

```ts
withName(name)
```

"This must match the Name of a Volume."

### fn spec.initContainers.volumeMounts.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.initContainers.volumeMounts.withSubPath

```ts
withSubPath(subPath)
```



## obj spec.livenessProbe

"LivenessProbe to be used in the Container."

### fn spec.livenessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.livenessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.livenessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.livenessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.livenessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.livenessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.livenessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.livenessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.livenessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.livenessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.livenessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.livenessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.livenessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.livenessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.livenessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.livenessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.maxScale

"MaxScale is the MaxScale specification that defines the MaxScale resource to be used with the current MariaDB.\nWhen enabling this field, MaxScaleRef is automatically set."

### fn spec.maxScale.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable a MaxScale instance to be used with the current MariaDB."

### fn spec.maxScale.withImage

```ts
withImage(image)
```

"Image name to be used by the MaxScale instances. The supported format is `<image>:<tag>`.\nOnly MariaDB official images are supported."

### fn spec.maxScale.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.maxScale.withReplicas

```ts
withReplicas(replicas)
```

"Replicas indicates the number of desired instances."

### fn spec.maxScale.withRequeueInterval

```ts
withRequeueInterval(requeueInterval)
```

"RequeueInterval is used to perform requeue reconciliations."

### fn spec.maxScale.withServices

```ts
withServices(services)
```

"Services define how the traffic is forwarded to the MariaDB servers."

### fn spec.maxScale.withServicesMixin

```ts
withServicesMixin(services)
```

"Services define how the traffic is forwarded to the MariaDB servers."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.admin

"Admin configures the admin REST API and GUI."

### fn spec.maxScale.admin.withGuiEnabled

```ts
withGuiEnabled(guiEnabled)
```

"GuiEnabled indicates whether the admin GUI should be enabled."

### fn spec.maxScale.admin.withPort

```ts
withPort(port)
```

"Port where the admin REST API and GUI will be exposed."

## obj spec.maxScale.auth

"Auth defines the credentials required for MaxScale to connect to MariaDB."

### fn spec.maxScale.auth.withAdminUsername

```ts
withAdminUsername(adminUsername)
```

"AdminUsername is an admin username to call the admin REST API. It is defaulted if not provided."

### fn spec.maxScale.auth.withClientMaxConnections

```ts
withClientMaxConnections(clientMaxConnections)
```

"ClientMaxConnections defines the maximum number of connections that the client can establish.\nIf HA is enabled, make sure to increase this value, as more MaxScale replicas implies more connections.\nIt defaults to 30 times the number of MaxScale replicas."

### fn spec.maxScale.auth.withClientUsername

```ts
withClientUsername(clientUsername)
```

"ClientUsername is the user to connect to MaxScale. It is defaulted if not provided."

### fn spec.maxScale.auth.withDeleteDefaultAdmin

```ts
withDeleteDefaultAdmin(deleteDefaultAdmin)
```

"DeleteDefaultAdmin determines whether the default admin user should be deleted after the initial configuration. If not provided, it defaults to true."

### fn spec.maxScale.auth.withGenerate

```ts
withGenerate(generate)
```

"Generate  defies whether the operator should generate users and grants for MaxScale to work.\nIt only supports MariaDBs specified via spec.mariaDbRef."

### fn spec.maxScale.auth.withMetricsUsername

```ts
withMetricsUsername(metricsUsername)
```

"MetricsUsername is an metrics username to call the REST API. It is defaulted if metrics are enabled."

### fn spec.maxScale.auth.withMonitorMaxConnections

```ts
withMonitorMaxConnections(monitorMaxConnections)
```

"MonitorMaxConnections defines the maximum number of connections that the monitor can establish.\nIf HA is enabled, make sure to increase this value, as more MaxScale replicas implies more connections.\nIt defaults to 30 times the number of MaxScale replicas."

### fn spec.maxScale.auth.withMonitorUsername

```ts
withMonitorUsername(monitorUsername)
```

"MonitorUsername is the user used by MaxScale monitor to connect to MariaDB server. It is defaulted if not provided."

### fn spec.maxScale.auth.withServerMaxConnections

```ts
withServerMaxConnections(serverMaxConnections)
```

"ServerMaxConnections defines the maximum number of connections that the server can establish.\nIf HA is enabled, make sure to increase this value, as more MaxScale replicas implies more connections.\nIt defaults to 30 times the number of MaxScale replicas."

### fn spec.maxScale.auth.withServerUsername

```ts
withServerUsername(serverUsername)
```

"ServerUsername is the user used by MaxScale to connect to MariaDB server. It is defaulted if not provided."

### fn spec.maxScale.auth.withSyncMaxConnections

```ts
withSyncMaxConnections(syncMaxConnections)
```

"SyncMaxConnections defines the maximum number of connections that the sync can establish.\nIf HA is enabled, make sure to increase this value, as more MaxScale replicas implies more connections.\nIt defaults to 30 times the number of MaxScale replicas."

### fn spec.maxScale.auth.withSyncUsername

```ts
withSyncUsername(syncUsername)
```

"MonitoSyncUsernamerUsername is the user used by MaxScale config sync to connect to MariaDB server. It is defaulted when HA is enabled."

## obj spec.maxScale.auth.adminPasswordSecretKeyRef

"AdminPasswordSecretKeyRef is Secret key reference to the admin password to call the admin REST API. It is defaulted if not provided."

### fn spec.maxScale.auth.adminPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.maxScale.auth.adminPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.maxScale.auth.adminPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.maxScale.auth.clientPasswordSecretKeyRef

"ClientPasswordSecretKeyRef is Secret key reference to the password to connect to MaxScale. It is defaulted if not provided.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.maxScale.auth.clientPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.maxScale.auth.clientPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.maxScale.auth.clientPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.maxScale.auth.metricsPasswordSecretKeyRef

"MetricsPasswordSecretKeyRef is Secret key reference to the metrics password to call the admib REST API. It is defaulted if metrics are enabled."

### fn spec.maxScale.auth.metricsPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.maxScale.auth.metricsPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.maxScale.auth.metricsPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.maxScale.auth.monitorPasswordSecretKeyRef

"MonitorPasswordSecretKeyRef is Secret key reference to the password used by MaxScale monitor to connect to MariaDB server. It is defaulted if not provided.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.maxScale.auth.monitorPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.maxScale.auth.monitorPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.maxScale.auth.monitorPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.maxScale.auth.serverPasswordSecretKeyRef

"ServerPasswordSecretKeyRef is Secret key reference to the password used by MaxScale to connect to MariaDB server. It is defaulted if not provided.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.maxScale.auth.serverPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.maxScale.auth.serverPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.maxScale.auth.serverPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.maxScale.auth.syncPasswordSecretKeyRef

"SyncPasswordSecretKeyRef is Secret key reference to the password used by MaxScale config to connect to MariaDB server. It is defaulted when HA is enabled.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.maxScale.auth.syncPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.maxScale.auth.syncPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.maxScale.auth.syncPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.maxScale.config

"Config defines the MaxScale configuration."

### fn spec.maxScale.config.withParams

```ts
withParams(params)
```

"Params is a key value pair of parameters to be used in the MaxScale static configuration file.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#global-settings."

### fn spec.maxScale.config.withParamsMixin

```ts
withParamsMixin(params)
```

"Params is a key value pair of parameters to be used in the MaxScale static configuration file.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#global-settings."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.config.sync

"Sync defines how to replicate configuration across MaxScale replicas. It is defaulted when HA is enabled."

### fn spec.maxScale.config.sync.withDatabase

```ts
withDatabase(database)
```

"Database is the MariaDB logical database where the 'maxscale_config' table will be created in order to persist and synchronize config changes. If not provided, it defaults to 'mysql'."

### fn spec.maxScale.config.sync.withInterval

```ts
withInterval(interval)
```

"Interval defines the config synchronization interval. It is defaulted if not provided."

### fn spec.maxScale.config.sync.withTimeout

```ts
withTimeout(timeout)
```

"Interval defines the config synchronization timeout. It is defaulted if not provided."

## obj spec.maxScale.config.volumeClaimTemplate

"VolumeClaimTemplate provides a template to define the PVCs for storing MaxScale runtime configuration files. It is defaulted if not provided."

### fn spec.maxScale.config.volumeClaimTemplate.withAccessModes

```ts
withAccessModes(accessModes)
```



### fn spec.maxScale.config.volumeClaimTemplate.withAccessModesMixin

```ts
withAccessModesMixin(accessModes)
```



**Note:** This function appends passed data to existing values

### fn spec.maxScale.config.volumeClaimTemplate.withStorageClassName

```ts
withStorageClassName(storageClassName)
```



## obj spec.maxScale.config.volumeClaimTemplate.metadata

"Metadata to be added to the PVC metadata."

### fn spec.maxScale.config.volumeClaimTemplate.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.maxScale.config.volumeClaimTemplate.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.config.volumeClaimTemplate.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.maxScale.config.volumeClaimTemplate.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.config.volumeClaimTemplate.resources

"VolumeResourceRequirements describes the storage resource requirements for a volume."

### fn spec.maxScale.config.volumeClaimTemplate.resources.withLimits

```ts
withLimits(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.maxScale.config.volumeClaimTemplate.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

### fn spec.maxScale.config.volumeClaimTemplate.resources.withRequests

```ts
withRequests(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.maxScale.config.volumeClaimTemplate.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

## obj spec.maxScale.config.volumeClaimTemplate.selector

"A label selector is a label query over a set of resources. The result of matchLabels and\nmatchExpressions are ANDed. An empty label selector matches all objects. A null\nlabel selector matches no objects."

### fn spec.maxScale.config.volumeClaimTemplate.selector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.maxScale.config.volumeClaimTemplate.selector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.config.volumeClaimTemplate.selector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

### fn spec.maxScale.config.volumeClaimTemplate.selector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.config.volumeClaimTemplate.selector.matchExpressions

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.maxScale.config.volumeClaimTemplate.selector.matchExpressions.withKey

```ts
withKey(key)
```

"key is the label key that the selector applies to."

### fn spec.maxScale.config.volumeClaimTemplate.selector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"operator represents a key's relationship to a set of values.\nValid operators are In, NotIn, Exists and DoesNotExist."

### fn spec.maxScale.config.volumeClaimTemplate.selector.matchExpressions.withValues

```ts
withValues(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

### fn spec.maxScale.config.volumeClaimTemplate.selector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.connection

"Connection provides a template to define the Connection for MaxScale."

### fn spec.maxScale.connection.withParams

```ts
withParams(params)
```

"Params to be used in the Connection."

### fn spec.maxScale.connection.withParamsMixin

```ts
withParamsMixin(params)
```

"Params to be used in the Connection."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.connection.withPort

```ts
withPort(port)
```

"Port to connect to. If not provided, it defaults to the MariaDB port or to the first MaxScale listener."

### fn spec.maxScale.connection.withSecretName

```ts
withSecretName(secretName)
```

"SecretName to be used in the Connection."

### fn spec.maxScale.connection.withServiceName

```ts
withServiceName(serviceName)
```

"ServiceName to be used in the Connection."

## obj spec.maxScale.connection.healthCheck

"HealthCheck to be used in the Connection."

### fn spec.maxScale.connection.healthCheck.withInterval

```ts
withInterval(interval)
```

"Interval used to perform health checks."

### fn spec.maxScale.connection.healthCheck.withRetryInterval

```ts
withRetryInterval(retryInterval)
```

"RetryInterval is the interval used to perform health check retries."

## obj spec.maxScale.connection.secretTemplate

"SecretTemplate to be used in the Connection."

### fn spec.maxScale.connection.secretTemplate.withDatabaseKey

```ts
withDatabaseKey(databaseKey)
```

"DatabaseKey to be used in the Secret."

### fn spec.maxScale.connection.secretTemplate.withFormat

```ts
withFormat(format)
```

"Format to be used in the Secret."

### fn spec.maxScale.connection.secretTemplate.withHostKey

```ts
withHostKey(hostKey)
```

"HostKey to be used in the Secret."

### fn spec.maxScale.connection.secretTemplate.withKey

```ts
withKey(key)
```

"Key to be used in the Secret."

### fn spec.maxScale.connection.secretTemplate.withPasswordKey

```ts
withPasswordKey(passwordKey)
```

"PasswordKey to be used in the Secret."

### fn spec.maxScale.connection.secretTemplate.withPortKey

```ts
withPortKey(portKey)
```

"PortKey to be used in the Secret."

### fn spec.maxScale.connection.secretTemplate.withUsernameKey

```ts
withUsernameKey(usernameKey)
```

"UsernameKey to be used in the Secret."

## obj spec.maxScale.connection.secretTemplate.metadata

"Metadata to be added to the Secret object."

### fn spec.maxScale.connection.secretTemplate.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.maxScale.connection.secretTemplate.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.connection.secretTemplate.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.maxScale.connection.secretTemplate.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.guiKubernetesService

"GuiKubernetesService define a template for a Kubernetes Service object to connect to MaxScale's GUI."

### fn spec.maxScale.guiKubernetesService.withAllocateLoadBalancerNodePorts

```ts
withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)
```

"AllocateLoadBalancerNodePorts Service field."

### fn spec.maxScale.guiKubernetesService.withExternalTrafficPolicy

```ts
withExternalTrafficPolicy(externalTrafficPolicy)
```

"ExternalTrafficPolicy Service field."

### fn spec.maxScale.guiKubernetesService.withLoadBalancerIP

```ts
withLoadBalancerIP(loadBalancerIP)
```

"LoadBalancerIP Service field."

### fn spec.maxScale.guiKubernetesService.withLoadBalancerSourceRanges

```ts
withLoadBalancerSourceRanges(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

### fn spec.maxScale.guiKubernetesService.withLoadBalancerSourceRangesMixin

```ts
withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.guiKubernetesService.withSessionAffinity

```ts
withSessionAffinity(sessionAffinity)
```

"SessionAffinity Service field."

### fn spec.maxScale.guiKubernetesService.withType

```ts
withType(type)
```

"Type is the Service type. One of `ClusterIP`, `NodePort` or `LoadBalancer`. If not defined, it defaults to `ClusterIP`."

## obj spec.maxScale.guiKubernetesService.metadata

"Metadata to be added to the Service metadata."

### fn spec.maxScale.guiKubernetesService.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.maxScale.guiKubernetesService.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.guiKubernetesService.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.maxScale.guiKubernetesService.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.kubernetesService

"KubernetesService defines a template for a Kubernetes Service object to connect to MaxScale."

### fn spec.maxScale.kubernetesService.withAllocateLoadBalancerNodePorts

```ts
withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)
```

"AllocateLoadBalancerNodePorts Service field."

### fn spec.maxScale.kubernetesService.withExternalTrafficPolicy

```ts
withExternalTrafficPolicy(externalTrafficPolicy)
```

"ExternalTrafficPolicy Service field."

### fn spec.maxScale.kubernetesService.withLoadBalancerIP

```ts
withLoadBalancerIP(loadBalancerIP)
```

"LoadBalancerIP Service field."

### fn spec.maxScale.kubernetesService.withLoadBalancerSourceRanges

```ts
withLoadBalancerSourceRanges(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

### fn spec.maxScale.kubernetesService.withLoadBalancerSourceRangesMixin

```ts
withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.kubernetesService.withSessionAffinity

```ts
withSessionAffinity(sessionAffinity)
```

"SessionAffinity Service field."

### fn spec.maxScale.kubernetesService.withType

```ts
withType(type)
```

"Type is the Service type. One of `ClusterIP`, `NodePort` or `LoadBalancer`. If not defined, it defaults to `ClusterIP`."

## obj spec.maxScale.kubernetesService.metadata

"Metadata to be added to the Service metadata."

### fn spec.maxScale.kubernetesService.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.maxScale.kubernetesService.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.kubernetesService.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.maxScale.kubernetesService.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics

"Metrics configures metrics and how to scrape them."

### fn spec.maxScale.metrics.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable Metrics"

## obj spec.maxScale.metrics.exporter

"Exporter defines the metrics exporter container."

### fn spec.maxScale.metrics.exporter.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.maxScale.metrics.exporter.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.withImage

```ts
withImage(image)
```

"Image name to be used as metrics exporter. The supported format is `<image>:<tag>`.\nOnly mysqld-exporter >= v0.15.0 is supported: https://github.com/prometheus/mysqld_exporter"

### fn spec.maxScale.metrics.exporter.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.maxScale.metrics.exporter.withImagePullSecrets

```ts
withImagePullSecrets(imagePullSecrets)
```

"ImagePullSecrets is the list of pull Secrets to be used to pull the image."

### fn spec.maxScale.metrics.exporter.withImagePullSecretsMixin

```ts
withImagePullSecretsMixin(imagePullSecrets)
```

"ImagePullSecrets is the list of pull Secrets to be used to pull the image."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.withNodeSelector

```ts
withNodeSelector(nodeSelector)
```

"NodeSelector to be used in the Pod."

### fn spec.maxScale.metrics.exporter.withNodeSelectorMixin

```ts
withNodeSelectorMixin(nodeSelector)
```

"NodeSelector to be used in the Pod."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.withPort

```ts
withPort(port)
```

"Port where the exporter will be listening for connections."

### fn spec.maxScale.metrics.exporter.withPriorityClassName

```ts
withPriorityClassName(priorityClassName)
```

"PriorityClassName to be used in the Pod."

### fn spec.maxScale.metrics.exporter.withTolerations

```ts
withTolerations(tolerations)
```

"Tolerations to be used in the Pod."

### fn spec.maxScale.metrics.exporter.withTolerationsMixin

```ts
withTolerationsMixin(tolerations)
```

"Tolerations to be used in the Pod."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity

"Affinity to be used in the Pod."

### fn spec.maxScale.metrics.exporter.affinity.withAntiAffinityEnabled

```ts
withAntiAffinityEnabled(antiAffinityEnabled)
```

"AntiAffinityEnabled configures PodAntiAffinity so each Pod is scheduled in a different Node, enabling HA.\nMake sure you have at least as many Nodes available as the replicas to not end up with unscheduled Pods."

## obj spec.maxScale.metrics.exporter.affinity.nodeAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeaffinity-v1-core"

### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselectorterm-v1-core"

### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withKey

```ts
withKey(key)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValues

```ts
withValues(values)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselector-v1-core"

### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTerms

```ts
withNodeSelectorTerms(nodeSelectorTerms)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTermsMixin

```ts
withNodeSelectorTermsMixin(nodeSelectorTerms)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withKey

```ts
withKey(key)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValues

```ts
withValues(values)
```



### fn spec.maxScale.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podantiaffinity-v1-core."

### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecution

```ts
withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podaffinityterm-v1-core."

### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.maxScale.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.imagePullSecrets

"ImagePullSecrets is the list of pull Secrets to be used to pull the image."

### fn spec.maxScale.metrics.exporter.imagePullSecrets.withName

```ts
withName(name)
```



## obj spec.maxScale.metrics.exporter.podMetadata

"PodMetadata defines extra metadata for the Pod."

### fn spec.maxScale.metrics.exporter.podMetadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.maxScale.metrics.exporter.podMetadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.podMetadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.maxScale.metrics.exporter.podMetadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.podSecurityContext

"SecurityContext holds pod-level security attributes and common container settings."

### fn spec.maxScale.metrics.exporter.podSecurityContext.withFsGroup

```ts
withFsGroup(fsGroup)
```



### fn spec.maxScale.metrics.exporter.podSecurityContext.withFsGroupChangePolicy

```ts
withFsGroupChangePolicy(fsGroupChangePolicy)
```

"PodFSGroupChangePolicy holds policies that will be used for applying fsGroup to a volume\nwhen volume is mounted."

### fn spec.maxScale.metrics.exporter.podSecurityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.maxScale.metrics.exporter.podSecurityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.maxScale.metrics.exporter.podSecurityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



### fn spec.maxScale.metrics.exporter.podSecurityContext.withSupplementalGroups

```ts
withSupplementalGroups(supplementalGroups)
```



### fn spec.maxScale.metrics.exporter.podSecurityContext.withSupplementalGroupsMixin

```ts
withSupplementalGroupsMixin(supplementalGroups)
```



**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.podSecurityContext.appArmorProfile

"AppArmorProfile defines a pod or container's AppArmor settings."

### fn spec.maxScale.metrics.exporter.podSecurityContext.appArmorProfile.withLocalhostProfile

```ts
withLocalhostProfile(localhostProfile)
```

"localhostProfile indicates a profile loaded on the node that should be used.\nThe profile must be preconfigured on the node to work.\nMust match the loaded name of the profile.\nMust be set if and only if type is \"Localhost\"."

### fn spec.maxScale.metrics.exporter.podSecurityContext.appArmorProfile.withType

```ts
withType(type)
```

"type indicates which kind of AppArmor profile will be applied.\nValid options are:\n  Localhost - a profile pre-loaded on the node.\n  RuntimeDefault - the container runtime's default profile.\n  Unconfined - no AppArmor enforcement."

## obj spec.maxScale.metrics.exporter.podSecurityContext.seLinuxOptions

"SELinuxOptions are the labels to be applied to the container"

### fn spec.maxScale.metrics.exporter.podSecurityContext.seLinuxOptions.withLevel

```ts
withLevel(level)
```

"Level is SELinux level label that applies to the container."

### fn spec.maxScale.metrics.exporter.podSecurityContext.seLinuxOptions.withRole

```ts
withRole(role)
```

"Role is a SELinux role label that applies to the container."

### fn spec.maxScale.metrics.exporter.podSecurityContext.seLinuxOptions.withType

```ts
withType(type)
```

"Type is a SELinux type label that applies to the container."

### fn spec.maxScale.metrics.exporter.podSecurityContext.seLinuxOptions.withUser

```ts
withUser(user)
```

"User is a SELinux user label that applies to the container."

## obj spec.maxScale.metrics.exporter.podSecurityContext.seccompProfile

"SeccompProfile defines a pod/container's seccomp profile settings.\nOnly one profile source may be set."

### fn spec.maxScale.metrics.exporter.podSecurityContext.seccompProfile.withLocalhostProfile

```ts
withLocalhostProfile(localhostProfile)
```

"localhostProfile indicates a profile defined in a file on the node should be used.\nThe profile must be preconfigured on the node to work.\nMust be a descending path, relative to the kubelet's configured seccomp profile location.\nMust be set if type is \"Localhost\". Must NOT be set for any other type."

### fn spec.maxScale.metrics.exporter.podSecurityContext.seccompProfile.withType

```ts
withType(type)
```

"type indicates which kind of seccomp profile will be applied.\nValid options are:\n\nLocalhost - a profile defined in a file on the node should be used.\nRuntimeDefault - the container runtime default profile should be used.\nUnconfined - no profile should be applied."

## obj spec.maxScale.metrics.exporter.resources

"Resources describes the compute resource requirements."

### fn spec.maxScale.metrics.exporter.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.maxScale.metrics.exporter.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.maxScale.metrics.exporter.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.securityContext

"SecurityContext holds container-level security attributes."

### fn spec.maxScale.metrics.exporter.securityContext.withAllowPrivilegeEscalation

```ts
withAllowPrivilegeEscalation(allowPrivilegeEscalation)
```



### fn spec.maxScale.metrics.exporter.securityContext.withPrivileged

```ts
withPrivileged(privileged)
```



### fn spec.maxScale.metrics.exporter.securityContext.withReadOnlyRootFilesystem

```ts
withReadOnlyRootFilesystem(readOnlyRootFilesystem)
```



### fn spec.maxScale.metrics.exporter.securityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.maxScale.metrics.exporter.securityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.maxScale.metrics.exporter.securityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



## obj spec.maxScale.metrics.exporter.securityContext.capabilities

"Adds and removes POSIX capabilities from running containers."

### fn spec.maxScale.metrics.exporter.securityContext.capabilities.withAdd

```ts
withAdd(add)
```

"Added capabilities"

### fn spec.maxScale.metrics.exporter.securityContext.capabilities.withAddMixin

```ts
withAddMixin(add)
```

"Added capabilities"

**Note:** This function appends passed data to existing values

### fn spec.maxScale.metrics.exporter.securityContext.capabilities.withDrop

```ts
withDrop(drop)
```

"Removed capabilities"

### fn spec.maxScale.metrics.exporter.securityContext.capabilities.withDropMixin

```ts
withDropMixin(drop)
```

"Removed capabilities"

**Note:** This function appends passed data to existing values

## obj spec.maxScale.metrics.exporter.tolerations

"Tolerations to be used in the Pod."

### fn spec.maxScale.metrics.exporter.tolerations.withEffect

```ts
withEffect(effect)
```

"Effect indicates the taint effect to match. Empty means match all taint effects.\nWhen specified, allowed values are NoSchedule, PreferNoSchedule and NoExecute."

### fn spec.maxScale.metrics.exporter.tolerations.withKey

```ts
withKey(key)
```

"Key is the taint key that the toleration applies to. Empty means match all taint keys.\nIf the key is empty, operator must be Exists; this combination means to match all values and all keys."

### fn spec.maxScale.metrics.exporter.tolerations.withOperator

```ts
withOperator(operator)
```

"Operator represents a key's relationship to the value.\nValid operators are Exists and Equal. Defaults to Equal.\nExists is equivalent to wildcard for value, so that a pod can\ntolerate all taints of a particular category."

### fn spec.maxScale.metrics.exporter.tolerations.withTolerationSeconds

```ts
withTolerationSeconds(tolerationSeconds)
```

"TolerationSeconds represents the period of time the toleration (which must be\nof effect NoExecute, otherwise this field is ignored) tolerates the taint. By default,\nit is not set, which means tolerate the taint forever (do not evict). Zero and\nnegative values will be treated as 0 (evict immediately) by the system."

### fn spec.maxScale.metrics.exporter.tolerations.withValue

```ts
withValue(value)
```

"Value is the taint value the toleration matches to.\nIf the operator is Exists, the value should be empty, otherwise just a regular string."

## obj spec.maxScale.metrics.serviceMonitor

"ServiceMonitor defines the ServiceMonior object."

### fn spec.maxScale.metrics.serviceMonitor.withInterval

```ts
withInterval(interval)
```

"Interval for scraping metrics."

### fn spec.maxScale.metrics.serviceMonitor.withJobLabel

```ts
withJobLabel(jobLabel)
```

"JobLabel to add to the ServiceMonitor object."

### fn spec.maxScale.metrics.serviceMonitor.withPrometheusRelease

```ts
withPrometheusRelease(prometheusRelease)
```

"PrometheusRelease is the release label to add to the ServiceMonitor object."

### fn spec.maxScale.metrics.serviceMonitor.withScrapeTimeout

```ts
withScrapeTimeout(scrapeTimeout)
```

"ScrapeTimeout defines the timeout for scraping metrics."

## obj spec.maxScale.monitor

"Monitor monitors MariaDB server instances."

### fn spec.maxScale.monitor.withCooperativeMonitoring

```ts
withCooperativeMonitoring(cooperativeMonitoring)
```

"CooperativeMonitoring enables coordination between multiple MaxScale instances running monitors. It is defaulted when HA is enabled."

### fn spec.maxScale.monitor.withInterval

```ts
withInterval(interval)
```

"Interval used to monitor MariaDB servers. It is defaulted if not provided."

### fn spec.maxScale.monitor.withModule

```ts
withModule(module)
```

"Module is the module to use to monitor MariaDB servers. It is mandatory when no MariaDB reference is provided."

### fn spec.maxScale.monitor.withName

```ts
withName(name)
```

"Name is the identifier of the monitor. It is defaulted if not provided."

### fn spec.maxScale.monitor.withParams

```ts
withParams(params)
```

"Params defines extra parameters to pass to the monitor.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-common-monitor-parameters/.\nMonitor specific parameter are also supported:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-galera-monitor/#galera-monitor-optional-parameters.\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-monitor/#configuration."

### fn spec.maxScale.monitor.withParamsMixin

```ts
withParamsMixin(params)
```

"Params defines extra parameters to pass to the monitor.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-common-monitor-parameters/.\nMonitor specific parameter are also supported:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-galera-monitor/#galera-monitor-optional-parameters.\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-monitor/#configuration."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.monitor.withSuspend

```ts
withSuspend(suspend)
```

"Suspend indicates whether the current resource should be suspended or not.\nThis can be useful for maintenance, as disabling the reconciliation prevents the operator from interfering with user operations during maintenance activities."

## obj spec.maxScale.podDisruptionBudget

"PodDisruptionBudget defines the budget for replica availability."

### fn spec.maxScale.podDisruptionBudget.withMaxUnavailable

```ts
withMaxUnavailable(maxUnavailable)
```

"MaxUnavailable defines the number of maximum unavailable Pods."

### fn spec.maxScale.podDisruptionBudget.withMinAvailable

```ts
withMinAvailable(minAvailable)
```

"MinAvailable defines the number of minimum available Pods."

## obj spec.maxScale.services

"Services define how the traffic is forwarded to the MariaDB servers."

### fn spec.maxScale.services.withName

```ts
withName(name)
```

"Name is the identifier of the MaxScale service."

### fn spec.maxScale.services.withParams

```ts
withParams(params)
```

"Params defines extra parameters to pass to the service.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#service_1.\nRouter specific parameter are also supported:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-readwritesplit/#configuration.\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-readconnroute/#configuration."

### fn spec.maxScale.services.withParamsMixin

```ts
withParamsMixin(params)
```

"Params defines extra parameters to pass to the service.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#service_1.\nRouter specific parameter are also supported:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-readwritesplit/#configuration.\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-readconnroute/#configuration."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.services.withRouter

```ts
withRouter(router)
```

"Router is the type of router to use."

### fn spec.maxScale.services.withSuspend

```ts
withSuspend(suspend)
```

"Suspend indicates whether the current resource should be suspended or not.\nThis can be useful for maintenance, as disabling the reconciliation prevents the operator from interfering with user operations during maintenance activities."

## obj spec.maxScale.services.listener

"MaxScaleListener defines how the MaxScale server will listen for connections."

### fn spec.maxScale.services.listener.withName

```ts
withName(name)
```

"Name is the identifier of the listener. It is defaulted if not provided"

### fn spec.maxScale.services.listener.withParams

```ts
withParams(params)
```

"Params defines extra parameters to pass to the listener.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#listener_1."

### fn spec.maxScale.services.listener.withParamsMixin

```ts
withParamsMixin(params)
```

"Params defines extra parameters to pass to the listener.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#listener_1."

**Note:** This function appends passed data to existing values

### fn spec.maxScale.services.listener.withPort

```ts
withPort(port)
```

"Port is the network port where the MaxScale server will listen."

### fn spec.maxScale.services.listener.withProtocol

```ts
withProtocol(protocol)
```

"Protocol is the MaxScale protocol to use when communicating with the client. If not provided, it defaults to MariaDBProtocol."

### fn spec.maxScale.services.listener.withSuspend

```ts
withSuspend(suspend)
```

"Suspend indicates whether the current resource should be suspended or not.\nThis can be useful for maintenance, as disabling the reconciliation prevents the operator from interfering with user operations during maintenance activities."

## obj spec.maxScale.tls

"TLS defines the PKI to be used with MaxScale."

### fn spec.maxScale.tls.withEnabled

```ts
withEnabled(enabled)
```

"Enabled indicates whether TLS is enabled, determining if certificates should be issued and mounted to the MaxScale instance.\nIt is enabled by default when the referred MariaDB instance (via mariaDbRef) has TLS enabled and enforced."

### fn spec.maxScale.tls.withReplicationSSLEnabled

```ts
withReplicationSSLEnabled(replicationSSLEnabled)
```

"ReplicationSSLEnabled specifies whether the replication SSL is enabled. If enabled, the SSL options will be added to the server configuration.\nIt is enabled by default when the referred MariaDB instance (via mariaDbRef) has replication enabled.\nIf the MariaDB servers are manually provided by the user via the 'servers' field, this must be set by the user as well."

### fn spec.maxScale.tls.withVerifyPeerCertificate

```ts
withVerifyPeerCertificate(verifyPeerCertificate)
```

"VerifyPeerCertificate specifies whether the peer certificate's signature should be validated against the CA.\nIt is disabled by default."

### fn spec.maxScale.tls.withVerifyPeerHost

```ts
withVerifyPeerHost(verifyPeerHost)
```

"VerifyPeerHost specifies whether the peer certificate's SANs should match the peer host.\nIt is disabled by default."

## obj spec.maxScale.tls.adminCASecretRef

"AdminCASecretRef is a reference to a Secret containing the admin certificate authority keypair. It is used to establish trust and issue certificates for the MaxScale's administrative REST API and GUI.\nOne of:\n- Secret containing both the 'ca.crt' and 'ca.key' keys. This allows you to bring your own CA to Kubernetes to issue certificates.\n- Secret containing only the 'ca.crt' in order to establish trust. In this case, either adminCertSecretRef or adminCertIssuerRef fields must be provided.\nIf not provided, a self-signed CA will be provisioned to issue the server certificate."

### fn spec.maxScale.tls.adminCASecretRef.withName

```ts
withName(name)
```



## obj spec.maxScale.tls.adminCertIssuerRef

"AdminCertIssuerRef is a reference to a cert-manager issuer object used to issue the MaxScale's administrative REST API and GUI certificate. cert-manager must be installed previously in the cluster.\nIt is mutually exclusive with adminCertSecretRef.\nBy default, the Secret field 'ca.crt' provisioned by cert-manager will be added to the trust chain. A custom trust bundle may be specified via adminCASecretRef."

### fn spec.maxScale.tls.adminCertIssuerRef.withGroup

```ts
withGroup(group)
```

"Group of the resource being referred to."

### fn spec.maxScale.tls.adminCertIssuerRef.withKind

```ts
withKind(kind)
```

"Kind of the resource being referred to."

### fn spec.maxScale.tls.adminCertIssuerRef.withName

```ts
withName(name)
```

"Name of the resource being referred to."

## obj spec.maxScale.tls.adminCertSecretRef

"AdminCertSecretRef is a reference to a TLS Secret used by the MaxScale's administrative REST API and GUI."

### fn spec.maxScale.tls.adminCertSecretRef.withName

```ts
withName(name)
```



## obj spec.maxScale.tls.listenerCASecretRef

"ListenerCASecretRef is a reference to a Secret containing the listener certificate authority keypair. It is used to establish trust and issue certificates for the MaxScale's listeners.\nOne of:\n- Secret containing both the 'ca.crt' and 'ca.key' keys. This allows you to bring your own CA to Kubernetes to issue certificates.\n- Secret containing only the 'ca.crt' in order to establish trust. In this case, either listenerCertSecretRef or listenerCertIssuerRef fields must be provided.\nIf not provided, a self-signed CA will be provisioned to issue the listener certificate."

### fn spec.maxScale.tls.listenerCASecretRef.withName

```ts
withName(name)
```



## obj spec.maxScale.tls.listenerCertIssuerRef

"ListenerCertIssuerRef is a reference to a cert-manager issuer object used to issue the MaxScale's listeners certificate. cert-manager must be installed previously in the cluster.\nIt is mutually exclusive with listenerCertSecretRef.\nBy default, the Secret field 'ca.crt' provisioned by cert-manager will be added to the trust chain. A custom trust bundle may be specified via listenerCASecretRef."

### fn spec.maxScale.tls.listenerCertIssuerRef.withGroup

```ts
withGroup(group)
```

"Group of the resource being referred to."

### fn spec.maxScale.tls.listenerCertIssuerRef.withKind

```ts
withKind(kind)
```

"Kind of the resource being referred to."

### fn spec.maxScale.tls.listenerCertIssuerRef.withName

```ts
withName(name)
```

"Name of the resource being referred to."

## obj spec.maxScale.tls.listenerCertSecretRef

"ListenerCertSecretRef is a reference to a TLS Secret used by the MaxScale's listeners."

### fn spec.maxScale.tls.listenerCertSecretRef.withName

```ts
withName(name)
```



## obj spec.maxScale.tls.serverCASecretRef

"ServerCASecretRef is a reference to a Secret containing the MariaDB server CA certificates. It is used to establish trust with MariaDB servers.\nThe Secret should contain a 'ca.crt' key in order to establish trust.\nIf not provided, and the reference to a MariaDB resource is set (mariaDbRef), it will be defaulted to the referred MariaDB CA bundle."

### fn spec.maxScale.tls.serverCASecretRef.withName

```ts
withName(name)
```



## obj spec.maxScale.tls.serverCertSecretRef

"ServerCertSecretRef is a reference to a TLS Secret used by MaxScale to connect to the MariaDB servers.\nIf not provided, and the reference to a MariaDB resource is set (mariaDbRef), it will be defaulted to the referred MariaDB client certificate (clientCertSecretRef)."

### fn spec.maxScale.tls.serverCertSecretRef.withName

```ts
withName(name)
```



## obj spec.maxScale.updateStrategy

"UpdateStrategy defines the update strategy for the StatefulSet object."

### fn spec.maxScale.updateStrategy.withType

```ts
withType(type)
```

"Type indicates the type of the StatefulSetUpdateStrategy.\nDefault is RollingUpdate."

## obj spec.maxScale.updateStrategy.rollingUpdate

"RollingUpdate is used to communicate parameters when Type is RollingUpdateStatefulSetStrategyType."

### fn spec.maxScale.updateStrategy.rollingUpdate.withMaxUnavailable

```ts
withMaxUnavailable(maxUnavailable)
```

"The maximum number of pods that can be unavailable during the update.\nValue can be an absolute number (ex: 5) or a percentage of desired pods (ex: 10%).\nAbsolute number is calculated from percentage by rounding up. This can not be 0.\nDefaults to 1. This field is alpha-level and is only honored by servers that enable the\nMaxUnavailableStatefulSet feature. The field applies to all pods in the range 0 to\nReplicas-1. That means if there is any unavailable pod in the range 0 to Replicas-1, it\nwill be counted towards MaxUnavailable."

### fn spec.maxScale.updateStrategy.rollingUpdate.withPartition

```ts
withPartition(partition)
```

"Partition indicates the ordinal at which the StatefulSet should be partitioned\nfor updates. During a rolling update, all pods from ordinal Replicas-1 to\nPartition are updated. All pods from ordinal Partition-1 to 0 remain untouched.\nThis is helpful in being able to do a canary based deployment. The default value is 0."

## obj spec.maxScaleRef

"MaxScaleRef is a reference to a MaxScale resource to be used with the current MariaDB.\nProviding this field implies delegating high availability tasks such as primary failover to MaxScale."

### fn spec.maxScaleRef.withName

```ts
withName(name)
```



### fn spec.maxScaleRef.withNamespace

```ts
withNamespace(namespace)
```



## obj spec.metrics

"Metrics configures metrics and how to scrape them."

### fn spec.metrics.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable Metrics"

### fn spec.metrics.withUsername

```ts
withUsername(username)
```

"Username is the username of the monitoring user used by the exporter."

## obj spec.metrics.exporter

"Exporter defines the metrics exporter container."

### fn spec.metrics.exporter.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.metrics.exporter.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.withImage

```ts
withImage(image)
```

"Image name to be used as metrics exporter. The supported format is `<image>:<tag>`.\nOnly mysqld-exporter >= v0.15.0 is supported: https://github.com/prometheus/mysqld_exporter"

### fn spec.metrics.exporter.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.metrics.exporter.withImagePullSecrets

```ts
withImagePullSecrets(imagePullSecrets)
```

"ImagePullSecrets is the list of pull Secrets to be used to pull the image."

### fn spec.metrics.exporter.withImagePullSecretsMixin

```ts
withImagePullSecretsMixin(imagePullSecrets)
```

"ImagePullSecrets is the list of pull Secrets to be used to pull the image."

**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.withNodeSelector

```ts
withNodeSelector(nodeSelector)
```

"NodeSelector to be used in the Pod."

### fn spec.metrics.exporter.withNodeSelectorMixin

```ts
withNodeSelectorMixin(nodeSelector)
```

"NodeSelector to be used in the Pod."

**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.withPort

```ts
withPort(port)
```

"Port where the exporter will be listening for connections."

### fn spec.metrics.exporter.withPriorityClassName

```ts
withPriorityClassName(priorityClassName)
```

"PriorityClassName to be used in the Pod."

### fn spec.metrics.exporter.withTolerations

```ts
withTolerations(tolerations)
```

"Tolerations to be used in the Pod."

### fn spec.metrics.exporter.withTolerationsMixin

```ts
withTolerationsMixin(tolerations)
```

"Tolerations to be used in the Pod."

**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity

"Affinity to be used in the Pod."

### fn spec.metrics.exporter.affinity.withAntiAffinityEnabled

```ts
withAntiAffinityEnabled(antiAffinityEnabled)
```

"AntiAffinityEnabled configures PodAntiAffinity so each Pod is scheduled in a different Node, enabling HA.\nMake sure you have at least as many Nodes available as the replicas to not end up with unscheduled Pods."

## obj spec.metrics.exporter.affinity.nodeAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeaffinity-v1-core"

### fn spec.metrics.exporter.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselectorterm-v1-core"

### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions



### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields



### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withKey

```ts
withKey(key)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValues

```ts
withValues(values)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselector-v1-core"

### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTerms

```ts
withNodeSelectorTerms(nodeSelectorTerms)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTermsMixin

```ts
withNodeSelectorTermsMixin(nodeSelectorTerms)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withKey

```ts
withKey(key)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValues

```ts
withValues(values)
```



### fn spec.metrics.exporter.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.podAntiAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podantiaffinity-v1-core."

### fn spec.metrics.exporter.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecution

```ts
withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podaffinityterm-v1-core."

### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions



### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution



### fn spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions



### fn spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.metrics.exporter.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.imagePullSecrets

"ImagePullSecrets is the list of pull Secrets to be used to pull the image."

### fn spec.metrics.exporter.imagePullSecrets.withName

```ts
withName(name)
```



## obj spec.metrics.exporter.podMetadata

"PodMetadata defines extra metadata for the Pod."

### fn spec.metrics.exporter.podMetadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.metrics.exporter.podMetadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.podMetadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.metrics.exporter.podMetadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.podSecurityContext

"SecurityContext holds pod-level security attributes and common container settings."

### fn spec.metrics.exporter.podSecurityContext.withFsGroup

```ts
withFsGroup(fsGroup)
```



### fn spec.metrics.exporter.podSecurityContext.withFsGroupChangePolicy

```ts
withFsGroupChangePolicy(fsGroupChangePolicy)
```

"PodFSGroupChangePolicy holds policies that will be used for applying fsGroup to a volume\nwhen volume is mounted."

### fn spec.metrics.exporter.podSecurityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.metrics.exporter.podSecurityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.metrics.exporter.podSecurityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



### fn spec.metrics.exporter.podSecurityContext.withSupplementalGroups

```ts
withSupplementalGroups(supplementalGroups)
```



### fn spec.metrics.exporter.podSecurityContext.withSupplementalGroupsMixin

```ts
withSupplementalGroupsMixin(supplementalGroups)
```



**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.podSecurityContext.appArmorProfile

"AppArmorProfile defines a pod or container's AppArmor settings."

### fn spec.metrics.exporter.podSecurityContext.appArmorProfile.withLocalhostProfile

```ts
withLocalhostProfile(localhostProfile)
```

"localhostProfile indicates a profile loaded on the node that should be used.\nThe profile must be preconfigured on the node to work.\nMust match the loaded name of the profile.\nMust be set if and only if type is \"Localhost\"."

### fn spec.metrics.exporter.podSecurityContext.appArmorProfile.withType

```ts
withType(type)
```

"type indicates which kind of AppArmor profile will be applied.\nValid options are:\n  Localhost - a profile pre-loaded on the node.\n  RuntimeDefault - the container runtime's default profile.\n  Unconfined - no AppArmor enforcement."

## obj spec.metrics.exporter.podSecurityContext.seLinuxOptions

"SELinuxOptions are the labels to be applied to the container"

### fn spec.metrics.exporter.podSecurityContext.seLinuxOptions.withLevel

```ts
withLevel(level)
```

"Level is SELinux level label that applies to the container."

### fn spec.metrics.exporter.podSecurityContext.seLinuxOptions.withRole

```ts
withRole(role)
```

"Role is a SELinux role label that applies to the container."

### fn spec.metrics.exporter.podSecurityContext.seLinuxOptions.withType

```ts
withType(type)
```

"Type is a SELinux type label that applies to the container."

### fn spec.metrics.exporter.podSecurityContext.seLinuxOptions.withUser

```ts
withUser(user)
```

"User is a SELinux user label that applies to the container."

## obj spec.metrics.exporter.podSecurityContext.seccompProfile

"SeccompProfile defines a pod/container's seccomp profile settings.\nOnly one profile source may be set."

### fn spec.metrics.exporter.podSecurityContext.seccompProfile.withLocalhostProfile

```ts
withLocalhostProfile(localhostProfile)
```

"localhostProfile indicates a profile defined in a file on the node should be used.\nThe profile must be preconfigured on the node to work.\nMust be a descending path, relative to the kubelet's configured seccomp profile location.\nMust be set if type is \"Localhost\". Must NOT be set for any other type."

### fn spec.metrics.exporter.podSecurityContext.seccompProfile.withType

```ts
withType(type)
```

"type indicates which kind of seccomp profile will be applied.\nValid options are:\n\nLocalhost - a profile defined in a file on the node should be used.\nRuntimeDefault - the container runtime default profile should be used.\nUnconfined - no profile should be applied."

## obj spec.metrics.exporter.resources

"Resources describes the compute resource requirements."

### fn spec.metrics.exporter.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.metrics.exporter.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.metrics.exporter.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.securityContext

"SecurityContext holds container-level security attributes."

### fn spec.metrics.exporter.securityContext.withAllowPrivilegeEscalation

```ts
withAllowPrivilegeEscalation(allowPrivilegeEscalation)
```



### fn spec.metrics.exporter.securityContext.withPrivileged

```ts
withPrivileged(privileged)
```



### fn spec.metrics.exporter.securityContext.withReadOnlyRootFilesystem

```ts
withReadOnlyRootFilesystem(readOnlyRootFilesystem)
```



### fn spec.metrics.exporter.securityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.metrics.exporter.securityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.metrics.exporter.securityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



## obj spec.metrics.exporter.securityContext.capabilities

"Adds and removes POSIX capabilities from running containers."

### fn spec.metrics.exporter.securityContext.capabilities.withAdd

```ts
withAdd(add)
```

"Added capabilities"

### fn spec.metrics.exporter.securityContext.capabilities.withAddMixin

```ts
withAddMixin(add)
```

"Added capabilities"

**Note:** This function appends passed data to existing values

### fn spec.metrics.exporter.securityContext.capabilities.withDrop

```ts
withDrop(drop)
```

"Removed capabilities"

### fn spec.metrics.exporter.securityContext.capabilities.withDropMixin

```ts
withDropMixin(drop)
```

"Removed capabilities"

**Note:** This function appends passed data to existing values

## obj spec.metrics.exporter.tolerations

"Tolerations to be used in the Pod."

### fn spec.metrics.exporter.tolerations.withEffect

```ts
withEffect(effect)
```

"Effect indicates the taint effect to match. Empty means match all taint effects.\nWhen specified, allowed values are NoSchedule, PreferNoSchedule and NoExecute."

### fn spec.metrics.exporter.tolerations.withKey

```ts
withKey(key)
```

"Key is the taint key that the toleration applies to. Empty means match all taint keys.\nIf the key is empty, operator must be Exists; this combination means to match all values and all keys."

### fn spec.metrics.exporter.tolerations.withOperator

```ts
withOperator(operator)
```

"Operator represents a key's relationship to the value.\nValid operators are Exists and Equal. Defaults to Equal.\nExists is equivalent to wildcard for value, so that a pod can\ntolerate all taints of a particular category."

### fn spec.metrics.exporter.tolerations.withTolerationSeconds

```ts
withTolerationSeconds(tolerationSeconds)
```

"TolerationSeconds represents the period of time the toleration (which must be\nof effect NoExecute, otherwise this field is ignored) tolerates the taint. By default,\nit is not set, which means tolerate the taint forever (do not evict). Zero and\nnegative values will be treated as 0 (evict immediately) by the system."

### fn spec.metrics.exporter.tolerations.withValue

```ts
withValue(value)
```

"Value is the taint value the toleration matches to.\nIf the operator is Exists, the value should be empty, otherwise just a regular string."

## obj spec.metrics.passwordSecretKeyRef

"PasswordSecretKeyRef is a reference to the password of the monitoring user used by the exporter.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.metrics.passwordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.metrics.passwordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.metrics.passwordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.metrics.serviceMonitor

"ServiceMonitor defines the ServiceMonior object."

### fn spec.metrics.serviceMonitor.withInterval

```ts
withInterval(interval)
```

"Interval for scraping metrics."

### fn spec.metrics.serviceMonitor.withJobLabel

```ts
withJobLabel(jobLabel)
```

"JobLabel to add to the ServiceMonitor object."

### fn spec.metrics.serviceMonitor.withPrometheusRelease

```ts
withPrometheusRelease(prometheusRelease)
```

"PrometheusRelease is the release label to add to the ServiceMonitor object."

### fn spec.metrics.serviceMonitor.withScrapeTimeout

```ts
withScrapeTimeout(scrapeTimeout)
```

"ScrapeTimeout defines the timeout for scraping metrics."

## obj spec.myCnfConfigMapKeyRef

"MyCnfConfigMapKeyRef is a reference to the my.cnf config file provided via a ConfigMap.\nIf not provided, it will be defaulted with a reference to a ConfigMap containing the MyCnf field.\nIf the referred ConfigMap is labeled with \"k8s.mariadb.com/watch\", an update to the Mariadb resource will be triggered when the ConfigMap is updated."

### fn spec.myCnfConfigMapKeyRef.withKey

```ts
withKey(key)
```



### fn spec.myCnfConfigMapKeyRef.withName

```ts
withName(name)
```



## obj spec.passwordHashSecretKeyRef

"PasswordHashSecretKeyRef is a reference to the password hash to be used by the initial User.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password hash."

### fn spec.passwordHashSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.passwordHashSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.passwordPlugin

"PasswordPlugin is a reference to the password plugin and arguments to be used by the initial User."

## obj spec.passwordPlugin.pluginArgSecretKeyRef

"PluginArgSecretKeyRef is a reference to the arguments to be provided to the authentication plugin for the User.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the authentication plugin arguments."

### fn spec.passwordPlugin.pluginArgSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.passwordPlugin.pluginArgSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.passwordPlugin.pluginNameSecretKeyRef

"PluginNameSecretKeyRef is a reference to the authentication plugin to be used by the User.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the authentication plugin."

### fn spec.passwordPlugin.pluginNameSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.passwordPlugin.pluginNameSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.passwordSecretKeyRef

"PasswordSecretKeyRef is a reference to a Secret that contains the password to be used by the initial User.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.passwordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.passwordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.passwordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.podDisruptionBudget

"PodDisruptionBudget defines the budget for replica availability."

### fn spec.podDisruptionBudget.withMaxUnavailable

```ts
withMaxUnavailable(maxUnavailable)
```

"MaxUnavailable defines the number of maximum unavailable Pods."

### fn spec.podDisruptionBudget.withMinAvailable

```ts
withMinAvailable(minAvailable)
```

"MinAvailable defines the number of minimum available Pods."

## obj spec.podMetadata

"PodMetadata defines extra metadata for the Pod."

### fn spec.podMetadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.podMetadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.podMetadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.podMetadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.podSecurityContext

"SecurityContext holds pod-level security attributes and common container settings."

### fn spec.podSecurityContext.withFsGroup

```ts
withFsGroup(fsGroup)
```



### fn spec.podSecurityContext.withFsGroupChangePolicy

```ts
withFsGroupChangePolicy(fsGroupChangePolicy)
```

"PodFSGroupChangePolicy holds policies that will be used for applying fsGroup to a volume\nwhen volume is mounted."

### fn spec.podSecurityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.podSecurityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.podSecurityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



### fn spec.podSecurityContext.withSupplementalGroups

```ts
withSupplementalGroups(supplementalGroups)
```



### fn spec.podSecurityContext.withSupplementalGroupsMixin

```ts
withSupplementalGroupsMixin(supplementalGroups)
```



**Note:** This function appends passed data to existing values

## obj spec.podSecurityContext.appArmorProfile

"AppArmorProfile defines a pod or container's AppArmor settings."

### fn spec.podSecurityContext.appArmorProfile.withLocalhostProfile

```ts
withLocalhostProfile(localhostProfile)
```

"localhostProfile indicates a profile loaded on the node that should be used.\nThe profile must be preconfigured on the node to work.\nMust match the loaded name of the profile.\nMust be set if and only if type is \"Localhost\"."

### fn spec.podSecurityContext.appArmorProfile.withType

```ts
withType(type)
```

"type indicates which kind of AppArmor profile will be applied.\nValid options are:\n  Localhost - a profile pre-loaded on the node.\n  RuntimeDefault - the container runtime's default profile.\n  Unconfined - no AppArmor enforcement."

## obj spec.podSecurityContext.seLinuxOptions

"SELinuxOptions are the labels to be applied to the container"

### fn spec.podSecurityContext.seLinuxOptions.withLevel

```ts
withLevel(level)
```

"Level is SELinux level label that applies to the container."

### fn spec.podSecurityContext.seLinuxOptions.withRole

```ts
withRole(role)
```

"Role is a SELinux role label that applies to the container."

### fn spec.podSecurityContext.seLinuxOptions.withType

```ts
withType(type)
```

"Type is a SELinux type label that applies to the container."

### fn spec.podSecurityContext.seLinuxOptions.withUser

```ts
withUser(user)
```

"User is a SELinux user label that applies to the container."

## obj spec.podSecurityContext.seccompProfile

"SeccompProfile defines a pod/container's seccomp profile settings.\nOnly one profile source may be set."

### fn spec.podSecurityContext.seccompProfile.withLocalhostProfile

```ts
withLocalhostProfile(localhostProfile)
```

"localhostProfile indicates a profile defined in a file on the node should be used.\nThe profile must be preconfigured on the node to work.\nMust be a descending path, relative to the kubelet's configured seccomp profile location.\nMust be set if type is \"Localhost\". Must NOT be set for any other type."

### fn spec.podSecurityContext.seccompProfile.withType

```ts
withType(type)
```

"type indicates which kind of seccomp profile will be applied.\nValid options are:\n\nLocalhost - a profile defined in a file on the node should be used.\nRuntimeDefault - the container runtime default profile should be used.\nUnconfined - no profile should be applied."

## obj spec.primaryConnection

"PrimaryConnection defines a template to configure the primary Connection object.\nThis Connection provides the initial User access to the initial Database.\nIt will make use of the PrimaryService to route network traffic to the primary Pod."

### fn spec.primaryConnection.withParams

```ts
withParams(params)
```

"Params to be used in the Connection."

### fn spec.primaryConnection.withParamsMixin

```ts
withParamsMixin(params)
```

"Params to be used in the Connection."

**Note:** This function appends passed data to existing values

### fn spec.primaryConnection.withPort

```ts
withPort(port)
```

"Port to connect to. If not provided, it defaults to the MariaDB port or to the first MaxScale listener."

### fn spec.primaryConnection.withSecretName

```ts
withSecretName(secretName)
```

"SecretName to be used in the Connection."

### fn spec.primaryConnection.withServiceName

```ts
withServiceName(serviceName)
```

"ServiceName to be used in the Connection."

## obj spec.primaryConnection.healthCheck

"HealthCheck to be used in the Connection."

### fn spec.primaryConnection.healthCheck.withInterval

```ts
withInterval(interval)
```

"Interval used to perform health checks."

### fn spec.primaryConnection.healthCheck.withRetryInterval

```ts
withRetryInterval(retryInterval)
```

"RetryInterval is the interval used to perform health check retries."

## obj spec.primaryConnection.secretTemplate

"SecretTemplate to be used in the Connection."

### fn spec.primaryConnection.secretTemplate.withDatabaseKey

```ts
withDatabaseKey(databaseKey)
```

"DatabaseKey to be used in the Secret."

### fn spec.primaryConnection.secretTemplate.withFormat

```ts
withFormat(format)
```

"Format to be used in the Secret."

### fn spec.primaryConnection.secretTemplate.withHostKey

```ts
withHostKey(hostKey)
```

"HostKey to be used in the Secret."

### fn spec.primaryConnection.secretTemplate.withKey

```ts
withKey(key)
```

"Key to be used in the Secret."

### fn spec.primaryConnection.secretTemplate.withPasswordKey

```ts
withPasswordKey(passwordKey)
```

"PasswordKey to be used in the Secret."

### fn spec.primaryConnection.secretTemplate.withPortKey

```ts
withPortKey(portKey)
```

"PortKey to be used in the Secret."

### fn spec.primaryConnection.secretTemplate.withUsernameKey

```ts
withUsernameKey(usernameKey)
```

"UsernameKey to be used in the Secret."

## obj spec.primaryConnection.secretTemplate.metadata

"Metadata to be added to the Secret object."

### fn spec.primaryConnection.secretTemplate.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.primaryConnection.secretTemplate.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.primaryConnection.secretTemplate.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.primaryConnection.secretTemplate.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.primaryService

"PrimaryService defines a template to configure the primary Service object.\nThe network traffic of this Service will be routed to the primary Pod."

### fn spec.primaryService.withAllocateLoadBalancerNodePorts

```ts
withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)
```

"AllocateLoadBalancerNodePorts Service field."

### fn spec.primaryService.withExternalTrafficPolicy

```ts
withExternalTrafficPolicy(externalTrafficPolicy)
```

"ExternalTrafficPolicy Service field."

### fn spec.primaryService.withLoadBalancerIP

```ts
withLoadBalancerIP(loadBalancerIP)
```

"LoadBalancerIP Service field."

### fn spec.primaryService.withLoadBalancerSourceRanges

```ts
withLoadBalancerSourceRanges(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

### fn spec.primaryService.withLoadBalancerSourceRangesMixin

```ts
withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

**Note:** This function appends passed data to existing values

### fn spec.primaryService.withSessionAffinity

```ts
withSessionAffinity(sessionAffinity)
```

"SessionAffinity Service field."

### fn spec.primaryService.withType

```ts
withType(type)
```

"Type is the Service type. One of `ClusterIP`, `NodePort` or `LoadBalancer`. If not defined, it defaults to `ClusterIP`."

## obj spec.primaryService.metadata

"Metadata to be added to the Service metadata."

### fn spec.primaryService.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.primaryService.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.primaryService.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.primaryService.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.readinessProbe

"ReadinessProbe to be used in the Container."

### fn spec.readinessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.readinessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.readinessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.readinessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.readinessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.readinessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.readinessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.readinessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.readinessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.readinessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.readinessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.readinessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.readinessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.readinessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.readinessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.readinessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.replication

"Replication configures high availability via replication. This feature is still in alpha, use Galera if you are looking for a more production-ready HA."

### fn spec.replication.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable replication."

### fn spec.replication.withGtidStrictMode

```ts
withGtidStrictMode(gtidStrictMode)
```

"GtidStrictMode determines whether the GTID strict mode is enabled.\nSee: https://mariadb.com/docs/server/ha-and-performance/standard-replication/gtid#gtid_strict_mode.\nIt is enabled by default."

### fn spec.replication.withSemiSyncAckTimeout

```ts
withSemiSyncAckTimeout(semiSyncAckTimeout)
```

"SemiSyncAckTimeout for the replica to acknowledge transactions to the primary.\nIt requires semi-synchronous replication to be enabled.\nSee: https://mariadb.com/docs/server/ha-and-performance/standard-replication/semisynchronous-replication#rpl_semi_sync_master_timeout"

### fn spec.replication.withSemiSyncEnabled

```ts
withSemiSyncEnabled(semiSyncEnabled)
```

"SemiSyncEnabled determines whether semi-synchronous replication is enabled.\nSemi-synchronous replication requires that at least one replica should have sent an ACK to the primary node\nbefore committing the transaction back to the client.\nSee: https://mariadb.com/docs/server/ha-and-performance/standard-replication/semisynchronous-replication\nIt is enabled by default"

### fn spec.replication.withSemiSyncWaitPoint

```ts
withSemiSyncWaitPoint(semiSyncWaitPoint)
```

"SemiSyncWaitPoint determines whether the transaction should wait for an ACK after having synced the binlog (AfterSync)\nor after having committed to the storage engine (AfterCommit, the default).\nIt requires semi-synchronous replication to be enabled.\nSee: https://mariadb.com/kb/en/semisynchronous-replication/#rpl_semi_sync_master_wait_point."

### fn spec.replication.withStandaloneProbes

```ts
withStandaloneProbes(standaloneProbes)
```

"StandaloneProbes indicates whether to use the default non-HA startup and liveness probes.\nIt is disabled by default"

### fn spec.replication.withSyncBinlog

```ts
withSyncBinlog(syncBinlog)
```

"SyncBinlog indicates after how many events the binary log is synchronized to the disk.\nSee: https://mariadb.com/docs/server/ha-and-performance/standard-replication/replication-and-binary-log-system-variables#sync_binlog"

## obj spec.replication.agent

"Agent is a sidecar agent that runs in the MariaDB Pod and co-operates with mariadb-operator."

### fn spec.replication.agent.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.replication.agent.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.replication.agent.withCommand

```ts
withCommand(command)
```

"Command to be used in the Container."

### fn spec.replication.agent.withCommandMixin

```ts
withCommandMixin(command)
```

"Command to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.replication.agent.withEnv

```ts
withEnv(env)
```

"Env represents the environment variables to be injected in a container."

### fn spec.replication.agent.withEnvFrom

```ts
withEnvFrom(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.replication.agent.withEnvFromMixin

```ts
withEnvFromMixin(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

**Note:** This function appends passed data to existing values

### fn spec.replication.agent.withEnvMixin

```ts
withEnvMixin(env)
```

"Env represents the environment variables to be injected in a container."

**Note:** This function appends passed data to existing values

### fn spec.replication.agent.withGracefulShutdownTimeout

```ts
withGracefulShutdownTimeout(gracefulShutdownTimeout)
```

"GracefulShutdownTimeout is the time we give to the agent container in order to gracefully terminate in-flight requests."

### fn spec.replication.agent.withImage

```ts
withImage(image)
```

"Image name to be used by the MariaDB instances. The supported format is `<image>:<tag>`."

### fn spec.replication.agent.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.replication.agent.withPort

```ts
withPort(port)
```

"Port where the agent will be listening for API connections."

### fn spec.replication.agent.withProbePort

```ts
withProbePort(probePort)
```

"Port where the agent will be listening for probe connections."

### fn spec.replication.agent.withVolumeMounts

```ts
withVolumeMounts(volumeMounts)
```

"VolumeMounts to be used in the Container."

### fn spec.replication.agent.withVolumeMountsMixin

```ts
withVolumeMountsMixin(volumeMounts)
```

"VolumeMounts to be used in the Container."

**Note:** This function appends passed data to existing values

## obj spec.replication.agent.basicAuth

"BasicAuth to be used by the agent container"

### fn spec.replication.agent.basicAuth.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable BasicAuth"

### fn spec.replication.agent.basicAuth.withUsername

```ts
withUsername(username)
```

"Username to be used for basic authentication"

## obj spec.replication.agent.basicAuth.passwordSecretKeyRef

"PasswordSecretKeyRef to be used for basic authentication"

### fn spec.replication.agent.basicAuth.passwordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.replication.agent.basicAuth.passwordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.replication.agent.basicAuth.passwordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.replication.agent.env

"Env represents the environment variables to be injected in a container."

### fn spec.replication.agent.env.withName

```ts
withName(name)
```

"Name of the environment variable. Must be a C_IDENTIFIER."

### fn spec.replication.agent.env.withValue

```ts
withValue(value)
```



## obj spec.replication.agent.env.valueFrom

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#envvarsource-v1-core."

## obj spec.replication.agent.env.valueFrom.configMapKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#configmapkeyselector-v1-core."

### fn spec.replication.agent.env.valueFrom.configMapKeyRef.withKey

```ts
withKey(key)
```



### fn spec.replication.agent.env.valueFrom.configMapKeyRef.withName

```ts
withName(name)
```



## obj spec.replication.agent.env.valueFrom.fieldRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#objectfieldselector-v1-core."

### fn spec.replication.agent.env.valueFrom.fieldRef.withApiVersion

```ts
withApiVersion(apiVersion)
```



### fn spec.replication.agent.env.valueFrom.fieldRef.withFieldPath

```ts
withFieldPath(fieldPath)
```



## obj spec.replication.agent.env.valueFrom.secretKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#secretkeyselector-v1-core."

### fn spec.replication.agent.env.valueFrom.secretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.replication.agent.env.valueFrom.secretKeyRef.withName

```ts
withName(name)
```



## obj spec.replication.agent.envFrom

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.replication.agent.envFrom.withPrefix

```ts
withPrefix(prefix)
```



## obj spec.replication.agent.envFrom.configMapRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.replication.agent.envFrom.configMapRef.withName

```ts
withName(name)
```



## obj spec.replication.agent.envFrom.secretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.replication.agent.envFrom.secretRef.withName

```ts
withName(name)
```



## obj spec.replication.agent.kubernetesAuth

"KubernetesAuth to be used by the agent container"

### fn spec.replication.agent.kubernetesAuth.withAuthDelegatorRoleName

```ts
withAuthDelegatorRoleName(authDelegatorRoleName)
```

"AuthDelegatorRoleName is the name of the ClusterRoleBinding that is associated with the \"system:auth-delegator\" ClusterRole.\nIt is necessary for creating TokenReview objects in order for the agent to validate the service account token."

### fn spec.replication.agent.kubernetesAuth.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable KubernetesAuth"

## obj spec.replication.agent.livenessProbe

"LivenessProbe to be used in the Container."

### fn spec.replication.agent.livenessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.replication.agent.livenessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.replication.agent.livenessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.replication.agent.livenessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.replication.agent.livenessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.replication.agent.livenessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.replication.agent.livenessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.replication.agent.livenessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.agent.livenessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.replication.agent.livenessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.replication.agent.livenessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.replication.agent.livenessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.replication.agent.livenessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.replication.agent.livenessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.replication.agent.livenessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.replication.agent.livenessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.replication.agent.readinessProbe

"ReadinessProbe to be used in the Container."

### fn spec.replication.agent.readinessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.replication.agent.readinessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.replication.agent.readinessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.replication.agent.readinessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.replication.agent.readinessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.replication.agent.readinessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.replication.agent.readinessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.replication.agent.readinessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.agent.readinessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.replication.agent.readinessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.replication.agent.readinessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.replication.agent.readinessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.replication.agent.readinessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.replication.agent.readinessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.replication.agent.readinessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.replication.agent.readinessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.replication.agent.resources

"Resources describes the compute resource requirements."

### fn spec.replication.agent.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.replication.agent.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.replication.agent.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.replication.agent.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.replication.agent.securityContext

"SecurityContext holds security configuration that will be applied to a container."

### fn spec.replication.agent.securityContext.withAllowPrivilegeEscalation

```ts
withAllowPrivilegeEscalation(allowPrivilegeEscalation)
```



### fn spec.replication.agent.securityContext.withPrivileged

```ts
withPrivileged(privileged)
```



### fn spec.replication.agent.securityContext.withReadOnlyRootFilesystem

```ts
withReadOnlyRootFilesystem(readOnlyRootFilesystem)
```



### fn spec.replication.agent.securityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.replication.agent.securityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.replication.agent.securityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



## obj spec.replication.agent.securityContext.capabilities

"Adds and removes POSIX capabilities from running containers."

### fn spec.replication.agent.securityContext.capabilities.withAdd

```ts
withAdd(add)
```

"Added capabilities"

### fn spec.replication.agent.securityContext.capabilities.withAddMixin

```ts
withAddMixin(add)
```

"Added capabilities"

**Note:** This function appends passed data to existing values

### fn spec.replication.agent.securityContext.capabilities.withDrop

```ts
withDrop(drop)
```

"Removed capabilities"

### fn spec.replication.agent.securityContext.capabilities.withDropMixin

```ts
withDropMixin(drop)
```

"Removed capabilities"

**Note:** This function appends passed data to existing values

## obj spec.replication.agent.startupProbe

"StartupProbe to be used in the Container."

### fn spec.replication.agent.startupProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.replication.agent.startupProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.replication.agent.startupProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.replication.agent.startupProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.replication.agent.startupProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.replication.agent.startupProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.replication.agent.startupProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.replication.agent.startupProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.agent.startupProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.replication.agent.startupProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.replication.agent.startupProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.replication.agent.startupProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.replication.agent.startupProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.replication.agent.startupProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.replication.agent.startupProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.replication.agent.startupProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.replication.agent.volumeMounts

"VolumeMounts to be used in the Container."

### fn spec.replication.agent.volumeMounts.withMountPath

```ts
withMountPath(mountPath)
```



### fn spec.replication.agent.volumeMounts.withName

```ts
withName(name)
```

"This must match the Name of a Volume."

### fn spec.replication.agent.volumeMounts.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.replication.agent.volumeMounts.withSubPath

```ts
withSubPath(subPath)
```



## obj spec.replication.initContainer

"InitContainer is an init container that runs in the MariaDB Pod and co-operates with mariadb-operator."

### fn spec.replication.initContainer.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.replication.initContainer.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.replication.initContainer.withCommand

```ts
withCommand(command)
```

"Command to be used in the Container."

### fn spec.replication.initContainer.withCommandMixin

```ts
withCommandMixin(command)
```

"Command to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.replication.initContainer.withEnv

```ts
withEnv(env)
```

"Env represents the environment variables to be injected in a container."

### fn spec.replication.initContainer.withEnvFrom

```ts
withEnvFrom(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.replication.initContainer.withEnvFromMixin

```ts
withEnvFromMixin(envFrom)
```

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

**Note:** This function appends passed data to existing values

### fn spec.replication.initContainer.withEnvMixin

```ts
withEnvMixin(env)
```

"Env represents the environment variables to be injected in a container."

**Note:** This function appends passed data to existing values

### fn spec.replication.initContainer.withImage

```ts
withImage(image)
```

"Image name to be used by the MariaDB instances. The supported format is `<image>:<tag>`."

### fn spec.replication.initContainer.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.replication.initContainer.withVolumeMounts

```ts
withVolumeMounts(volumeMounts)
```

"VolumeMounts to be used in the Container."

### fn spec.replication.initContainer.withVolumeMountsMixin

```ts
withVolumeMountsMixin(volumeMounts)
```

"VolumeMounts to be used in the Container."

**Note:** This function appends passed data to existing values

## obj spec.replication.initContainer.env

"Env represents the environment variables to be injected in a container."

### fn spec.replication.initContainer.env.withName

```ts
withName(name)
```

"Name of the environment variable. Must be a C_IDENTIFIER."

### fn spec.replication.initContainer.env.withValue

```ts
withValue(value)
```



## obj spec.replication.initContainer.env.valueFrom

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#envvarsource-v1-core."

## obj spec.replication.initContainer.env.valueFrom.configMapKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#configmapkeyselector-v1-core."

### fn spec.replication.initContainer.env.valueFrom.configMapKeyRef.withKey

```ts
withKey(key)
```



### fn spec.replication.initContainer.env.valueFrom.configMapKeyRef.withName

```ts
withName(name)
```



## obj spec.replication.initContainer.env.valueFrom.fieldRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#objectfieldselector-v1-core."

### fn spec.replication.initContainer.env.valueFrom.fieldRef.withApiVersion

```ts
withApiVersion(apiVersion)
```



### fn spec.replication.initContainer.env.valueFrom.fieldRef.withFieldPath

```ts
withFieldPath(fieldPath)
```



## obj spec.replication.initContainer.env.valueFrom.secretKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#secretkeyselector-v1-core."

### fn spec.replication.initContainer.env.valueFrom.secretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.replication.initContainer.env.valueFrom.secretKeyRef.withName

```ts
withName(name)
```



## obj spec.replication.initContainer.envFrom

"EnvFrom represents the references (via ConfigMap and Secrets) to environment variables to be injected in the container."

### fn spec.replication.initContainer.envFrom.withPrefix

```ts
withPrefix(prefix)
```



## obj spec.replication.initContainer.envFrom.configMapRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.replication.initContainer.envFrom.configMapRef.withName

```ts
withName(name)
```



## obj spec.replication.initContainer.envFrom.secretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.replication.initContainer.envFrom.secretRef.withName

```ts
withName(name)
```



## obj spec.replication.initContainer.livenessProbe

"LivenessProbe to be used in the Container."

### fn spec.replication.initContainer.livenessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.replication.initContainer.livenessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.replication.initContainer.livenessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.replication.initContainer.livenessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.replication.initContainer.livenessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.replication.initContainer.livenessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.replication.initContainer.livenessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.replication.initContainer.livenessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.initContainer.livenessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.replication.initContainer.livenessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.replication.initContainer.livenessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.replication.initContainer.livenessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.replication.initContainer.livenessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.replication.initContainer.livenessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.replication.initContainer.livenessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.replication.initContainer.livenessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.replication.initContainer.readinessProbe

"ReadinessProbe to be used in the Container."

### fn spec.replication.initContainer.readinessProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.replication.initContainer.readinessProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.replication.initContainer.readinessProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.replication.initContainer.readinessProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.replication.initContainer.readinessProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.replication.initContainer.readinessProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.replication.initContainer.readinessProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.replication.initContainer.readinessProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.initContainer.readinessProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.replication.initContainer.readinessProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.replication.initContainer.readinessProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.replication.initContainer.readinessProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.replication.initContainer.readinessProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.replication.initContainer.readinessProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.replication.initContainer.readinessProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.replication.initContainer.readinessProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.replication.initContainer.resources

"Resources describes the compute resource requirements."

### fn spec.replication.initContainer.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.replication.initContainer.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.replication.initContainer.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.replication.initContainer.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.replication.initContainer.securityContext

"SecurityContext holds security configuration that will be applied to a container."

### fn spec.replication.initContainer.securityContext.withAllowPrivilegeEscalation

```ts
withAllowPrivilegeEscalation(allowPrivilegeEscalation)
```



### fn spec.replication.initContainer.securityContext.withPrivileged

```ts
withPrivileged(privileged)
```



### fn spec.replication.initContainer.securityContext.withReadOnlyRootFilesystem

```ts
withReadOnlyRootFilesystem(readOnlyRootFilesystem)
```



### fn spec.replication.initContainer.securityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.replication.initContainer.securityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.replication.initContainer.securityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



## obj spec.replication.initContainer.securityContext.capabilities

"Adds and removes POSIX capabilities from running containers."

### fn spec.replication.initContainer.securityContext.capabilities.withAdd

```ts
withAdd(add)
```

"Added capabilities"

### fn spec.replication.initContainer.securityContext.capabilities.withAddMixin

```ts
withAddMixin(add)
```

"Added capabilities"

**Note:** This function appends passed data to existing values

### fn spec.replication.initContainer.securityContext.capabilities.withDrop

```ts
withDrop(drop)
```

"Removed capabilities"

### fn spec.replication.initContainer.securityContext.capabilities.withDropMixin

```ts
withDropMixin(drop)
```

"Removed capabilities"

**Note:** This function appends passed data to existing values

## obj spec.replication.initContainer.startupProbe

"StartupProbe to be used in the Container."

### fn spec.replication.initContainer.startupProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.replication.initContainer.startupProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.replication.initContainer.startupProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.replication.initContainer.startupProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.replication.initContainer.startupProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.replication.initContainer.startupProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.replication.initContainer.startupProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.replication.initContainer.startupProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.initContainer.startupProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.replication.initContainer.startupProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.replication.initContainer.startupProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.replication.initContainer.startupProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.replication.initContainer.startupProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.replication.initContainer.startupProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.replication.initContainer.startupProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.replication.initContainer.startupProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.replication.initContainer.volumeMounts

"VolumeMounts to be used in the Container."

### fn spec.replication.initContainer.volumeMounts.withMountPath

```ts
withMountPath(mountPath)
```



### fn spec.replication.initContainer.volumeMounts.withName

```ts
withName(name)
```

"This must match the Name of a Volume."

### fn spec.replication.initContainer.volumeMounts.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.replication.initContainer.volumeMounts.withSubPath

```ts
withSubPath(subPath)
```



## obj spec.replication.primary

"Primary is the replication configuration for the primary node."

### fn spec.replication.primary.withAutoFailover

```ts
withAutoFailover(autoFailover)
```

"AutoFailover indicates whether the operator should automatically update PodIndex to perform an automatic primary failover.\nIt is enabled by default."

### fn spec.replication.primary.withAutoFailoverDelay

```ts
withAutoFailoverDelay(autoFailoverDelay)
```

"AutoFailoverDelay indicates the duration before performing an automatic primary failover.\nBy default, no extra delay is added."

### fn spec.replication.primary.withPodIndex

```ts
withPodIndex(podIndex)
```

"PodIndex is the StatefulSet index of the primary node. The user may change this field to perform a manual switchover."

## obj spec.replication.replica

"ReplicaReplication is the replication configuration for the replica nodes."

### fn spec.replication.replica.withConnectionRetrySeconds

```ts
withConnectionRetrySeconds(connectionRetrySeconds)
```

"ConnectionRetrySeconds is the number of seconds that the replica will wait between connection retries.\nSee: https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/replication-statements/change-master-to#master_connect_retry."

### fn spec.replication.replica.withGtid

```ts
withGtid(gtid)
```

"Gtid indicates which Global Transaction ID (GTID) position mode should be used when connecting a replica to the master.\nBy default, CurrentPos is used.\nSee: https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/replication-statements/change-master-to#master_use_gtid."

### fn spec.replication.replica.withMaxLagSeconds

```ts
withMaxLagSeconds(maxLagSeconds)
```

"MaxLagSeconds is the maximum number of seconds that replicas are allowed to lag behind the primary.\nIf a replica exceeds this threshold, it is marked as not ready and read queries will no longer be forwarded to it.\nIf not provided, it defaults to 0, which means that replicas are not allowed to lag behind the primary (recommended).\nLagged replicas will not be taken into account as candidates for the new primary during failover,\nand they will block other operations, such as switchover and upgrade.\nThis field is not taken into account by MaxScale, you can define the maximum lag as router parameters.\nSee: https://mariadb.com/docs/maxscale/reference/maxscale-routers/maxscale-readwritesplit#max_replication_lag."

### fn spec.replication.replica.withSyncTimeout

```ts
withSyncTimeout(syncTimeout)
```

"SyncTimeout defines the timeout for the synchronization phase during switchover and failover operations.\nDuring switchover, all replicas must be synced with the current primary before promoting the new primary.\nDuring failover, the new primary must be synced before being promoted as primary. This implies processing all the events in the relay log.\nWhen the timeout is reached, the operator restarts the operation from the beginning.\nIt defaults to 10s.\nSee: https://mariadb.com/docs/server/reference/sql-functions/secondary-functions/miscellaneous-functions/master_gtid_wait"

## obj spec.replication.replica.bootstrapFrom

"ReplicaBootstrapFrom defines the data sources used to bootstrap new replicas.\nThis will be used as part of the scaling out and recovery operations, when new replicas are created.\nIf not provided, scale out and recovery operations will return an error."

## obj spec.replication.replica.bootstrapFrom.physicalBackupTemplateRef

"PhysicalBackupTemplateRef is a reference to a PhysicalBackup object that will be used as template to create a new PhysicalBackup object\nused synchronize the data from an up to date replica to the new replica to be bootstrapped."

### fn spec.replication.replica.bootstrapFrom.physicalBackupTemplateRef.withName

```ts
withName(name)
```



## obj spec.replication.replica.bootstrapFrom.restoreJob

"RestoreJob defines additional properties for the Job used to perform the restoration."

### fn spec.replication.replica.bootstrapFrom.restoreJob.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.replication.replica.bootstrapFrom.restoreJob.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.replication.replica.bootstrapFrom.restoreJob.withNodeSelector

```ts
withNodeSelector(nodeSelector)
```

"NodeSelector to be used in the Pod."

### fn spec.replication.replica.bootstrapFrom.restoreJob.withNodeSelectorMixin

```ts
withNodeSelectorMixin(nodeSelector)
```

"NodeSelector to be used in the Pod."

**Note:** This function appends passed data to existing values

### fn spec.replication.replica.bootstrapFrom.restoreJob.withTolerations

```ts
withTolerations(tolerations)
```

"Tolerations to be used in the Pod."

### fn spec.replication.replica.bootstrapFrom.restoreJob.withTolerationsMixin

```ts
withTolerationsMixin(tolerations)
```

"Tolerations to be used in the Pod."

**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity

"Affinity to be used in the Pod."

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.withAntiAffinityEnabled

```ts
withAntiAffinityEnabled(antiAffinityEnabled)
```

"AntiAffinityEnabled configures PodAntiAffinity so each Pod is scheduled in a different Node, enabling HA.\nMake sure you have at least as many Nodes available as the replicas to not end up with unscheduled Pods."

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeaffinity-v1-core"

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselectorterm-v1-core"

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withKey

```ts
withKey(key)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValues

```ts
withValues(values)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.preferredDuringSchedulingIgnoredDuringExecution.preference.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nodeselector-v1-core"

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTerms

```ts
withNodeSelectorTerms(nodeSelectorTerms)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.withNodeSelectorTermsMixin

```ts
withNodeSelectorTermsMixin(nodeSelectorTerms)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFields

```ts
withMatchFields(matchFields)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.withMatchFieldsMixin

```ts
withMatchFieldsMixin(matchFields)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withKey

```ts
withKey(key)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withOperator

```ts
withOperator(operator)
```

"A node selector operator is the set of operators that can be used in\na node selector requirement."

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValues

```ts
withValues(values)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.nodeAffinity.requiredDuringSchedulingIgnoredDuringExecution.nodeSelectorTerms.matchFields.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podantiaffinity-v1-core."

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecution

```ts
withPreferredDuringSchedulingIgnoredDuringExecution(preferredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.withPreferredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withPreferredDuringSchedulingIgnoredDuringExecutionMixin(preferredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecution

```ts
withRequiredDuringSchedulingIgnoredDuringExecution(requiredDuringSchedulingIgnoredDuringExecution)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.withRequiredDuringSchedulingIgnoredDuringExecutionMixin

```ts
withRequiredDuringSchedulingIgnoredDuringExecutionMixin(requiredDuringSchedulingIgnoredDuringExecution)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.withWeight

```ts
withWeight(weight)
```



## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#podaffinityterm-v1-core."

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution.podAffinityTerm.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#labelselector-v1-meta"

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```



**Note:** This function appends passed data to existing values

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"A label selector operator is the set of operators that can be used in a selector requirement."

### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```



### fn spec.replication.replica.bootstrapFrom.restoreJob.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```



**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.metadata

"Metadata defines additional metadata for the bootstrap Jobs."

### fn spec.replication.replica.bootstrapFrom.restoreJob.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.replication.replica.bootstrapFrom.restoreJob.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.replication.replica.bootstrapFrom.restoreJob.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.replication.replica.bootstrapFrom.restoreJob.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.resources

"Resources describes the compute resource requirements."

### fn spec.replication.replica.bootstrapFrom.restoreJob.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.replication.replica.bootstrapFrom.restoreJob.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.replication.replica.bootstrapFrom.restoreJob.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.replication.replica.bootstrapFrom.restoreJob.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.replication.replica.bootstrapFrom.restoreJob.tolerations

"Tolerations to be used in the Pod."

### fn spec.replication.replica.bootstrapFrom.restoreJob.tolerations.withEffect

```ts
withEffect(effect)
```

"Effect indicates the taint effect to match. Empty means match all taint effects.\nWhen specified, allowed values are NoSchedule, PreferNoSchedule and NoExecute."

### fn spec.replication.replica.bootstrapFrom.restoreJob.tolerations.withKey

```ts
withKey(key)
```

"Key is the taint key that the toleration applies to. Empty means match all taint keys.\nIf the key is empty, operator must be Exists; this combination means to match all values and all keys."

### fn spec.replication.replica.bootstrapFrom.restoreJob.tolerations.withOperator

```ts
withOperator(operator)
```

"Operator represents a key's relationship to the value.\nValid operators are Exists and Equal. Defaults to Equal.\nExists is equivalent to wildcard for value, so that a pod can\ntolerate all taints of a particular category."

### fn spec.replication.replica.bootstrapFrom.restoreJob.tolerations.withTolerationSeconds

```ts
withTolerationSeconds(tolerationSeconds)
```

"TolerationSeconds represents the period of time the toleration (which must be\nof effect NoExecute, otherwise this field is ignored) tolerates the taint. By default,\nit is not set, which means tolerate the taint forever (do not evict). Zero and\nnegative values will be treated as 0 (evict immediately) by the system."

### fn spec.replication.replica.bootstrapFrom.restoreJob.tolerations.withValue

```ts
withValue(value)
```

"Value is the taint value the toleration matches to.\nIf the operator is Exists, the value should be empty, otherwise just a regular string."

## obj spec.replication.replica.recovery

"ReplicaRecovery defines how the replicas should be recovered after they enter an error state.\nThis process deletes data from faulty replicas and recreates them using the source defined in the bootstrapFrom field.\nIt is disabled by default, and it requires the bootstrapFrom field to be set."

### fn spec.replication.replica.recovery.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable replica recovery."

### fn spec.replication.replica.recovery.withErrorDurationThreshold

```ts
withErrorDurationThreshold(errorDurationThreshold)
```

"ErrorDurationThreshold defines the time duration after which, if a replica continues to report errors,\nthe operator will initiate the recovery process for that replica.\nThis threshold applies only to error codes not identified as recoverable by the operator.\nErrors identified as recoverable will trigger the recovery process immediately.\nIt defaults to 5 minutes."

## obj spec.replication.replica.replPasswordSecretKeyRef

"ReplPasswordSecretKeyRef provides a reference to the Secret to use as password for the replication user.\nBy default, a random password will be generated."

### fn spec.replication.replica.replPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.replication.replica.replPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.replication.replica.replPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.resources

"Resources describes the compute resource requirements."

### fn spec.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.rootPasswordSecretKeyRef

"RootPasswordSecretKeyRef is a reference to a Secret key containing the root password."

### fn spec.rootPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.rootPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.rootPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.secondaryConnection

"SecondaryConnection defines a template to configure the secondary Connection object.\nThis Connection provides the initial User access to the initial Database.\nIt will make use of the SecondaryService to route network traffic to the secondary Pods."

### fn spec.secondaryConnection.withParams

```ts
withParams(params)
```

"Params to be used in the Connection."

### fn spec.secondaryConnection.withParamsMixin

```ts
withParamsMixin(params)
```

"Params to be used in the Connection."

**Note:** This function appends passed data to existing values

### fn spec.secondaryConnection.withPort

```ts
withPort(port)
```

"Port to connect to. If not provided, it defaults to the MariaDB port or to the first MaxScale listener."

### fn spec.secondaryConnection.withSecretName

```ts
withSecretName(secretName)
```

"SecretName to be used in the Connection."

### fn spec.secondaryConnection.withServiceName

```ts
withServiceName(serviceName)
```

"ServiceName to be used in the Connection."

## obj spec.secondaryConnection.healthCheck

"HealthCheck to be used in the Connection."

### fn spec.secondaryConnection.healthCheck.withInterval

```ts
withInterval(interval)
```

"Interval used to perform health checks."

### fn spec.secondaryConnection.healthCheck.withRetryInterval

```ts
withRetryInterval(retryInterval)
```

"RetryInterval is the interval used to perform health check retries."

## obj spec.secondaryConnection.secretTemplate

"SecretTemplate to be used in the Connection."

### fn spec.secondaryConnection.secretTemplate.withDatabaseKey

```ts
withDatabaseKey(databaseKey)
```

"DatabaseKey to be used in the Secret."

### fn spec.secondaryConnection.secretTemplate.withFormat

```ts
withFormat(format)
```

"Format to be used in the Secret."

### fn spec.secondaryConnection.secretTemplate.withHostKey

```ts
withHostKey(hostKey)
```

"HostKey to be used in the Secret."

### fn spec.secondaryConnection.secretTemplate.withKey

```ts
withKey(key)
```

"Key to be used in the Secret."

### fn spec.secondaryConnection.secretTemplate.withPasswordKey

```ts
withPasswordKey(passwordKey)
```

"PasswordKey to be used in the Secret."

### fn spec.secondaryConnection.secretTemplate.withPortKey

```ts
withPortKey(portKey)
```

"PortKey to be used in the Secret."

### fn spec.secondaryConnection.secretTemplate.withUsernameKey

```ts
withUsernameKey(usernameKey)
```

"UsernameKey to be used in the Secret."

## obj spec.secondaryConnection.secretTemplate.metadata

"Metadata to be added to the Secret object."

### fn spec.secondaryConnection.secretTemplate.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.secondaryConnection.secretTemplate.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.secondaryConnection.secretTemplate.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.secondaryConnection.secretTemplate.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.secondaryService

"SecondaryService defines a template to configure the secondary Service object.\nThe network traffic of this Service will be routed to the secondary Pods."

### fn spec.secondaryService.withAllocateLoadBalancerNodePorts

```ts
withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)
```

"AllocateLoadBalancerNodePorts Service field."

### fn spec.secondaryService.withExternalTrafficPolicy

```ts
withExternalTrafficPolicy(externalTrafficPolicy)
```

"ExternalTrafficPolicy Service field."

### fn spec.secondaryService.withLoadBalancerIP

```ts
withLoadBalancerIP(loadBalancerIP)
```

"LoadBalancerIP Service field."

### fn spec.secondaryService.withLoadBalancerSourceRanges

```ts
withLoadBalancerSourceRanges(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

### fn spec.secondaryService.withLoadBalancerSourceRangesMixin

```ts
withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

**Note:** This function appends passed data to existing values

### fn spec.secondaryService.withSessionAffinity

```ts
withSessionAffinity(sessionAffinity)
```

"SessionAffinity Service field."

### fn spec.secondaryService.withType

```ts
withType(type)
```

"Type is the Service type. One of `ClusterIP`, `NodePort` or `LoadBalancer`. If not defined, it defaults to `ClusterIP`."

## obj spec.secondaryService.metadata

"Metadata to be added to the Service metadata."

### fn spec.secondaryService.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.secondaryService.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.secondaryService.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.secondaryService.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.securityContext

"SecurityContext holds security configuration that will be applied to a container."

### fn spec.securityContext.withAllowPrivilegeEscalation

```ts
withAllowPrivilegeEscalation(allowPrivilegeEscalation)
```



### fn spec.securityContext.withPrivileged

```ts
withPrivileged(privileged)
```



### fn spec.securityContext.withReadOnlyRootFilesystem

```ts
withReadOnlyRootFilesystem(readOnlyRootFilesystem)
```



### fn spec.securityContext.withRunAsGroup

```ts
withRunAsGroup(runAsGroup)
```



### fn spec.securityContext.withRunAsNonRoot

```ts
withRunAsNonRoot(runAsNonRoot)
```



### fn spec.securityContext.withRunAsUser

```ts
withRunAsUser(runAsUser)
```



## obj spec.securityContext.capabilities

"Adds and removes POSIX capabilities from running containers."

### fn spec.securityContext.capabilities.withAdd

```ts
withAdd(add)
```

"Added capabilities"

### fn spec.securityContext.capabilities.withAddMixin

```ts
withAddMixin(add)
```

"Added capabilities"

**Note:** This function appends passed data to existing values

### fn spec.securityContext.capabilities.withDrop

```ts
withDrop(drop)
```

"Removed capabilities"

### fn spec.securityContext.capabilities.withDropMixin

```ts
withDropMixin(drop)
```

"Removed capabilities"

**Note:** This function appends passed data to existing values

## obj spec.service

"Service defines a template to configure the general Service object.\nThe network traffic of this Service will be routed to all Pods."

### fn spec.service.withAllocateLoadBalancerNodePorts

```ts
withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)
```

"AllocateLoadBalancerNodePorts Service field."

### fn spec.service.withExternalTrafficPolicy

```ts
withExternalTrafficPolicy(externalTrafficPolicy)
```

"ExternalTrafficPolicy Service field."

### fn spec.service.withLoadBalancerIP

```ts
withLoadBalancerIP(loadBalancerIP)
```

"LoadBalancerIP Service field."

### fn spec.service.withLoadBalancerSourceRanges

```ts
withLoadBalancerSourceRanges(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

### fn spec.service.withLoadBalancerSourceRangesMixin

```ts
withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

**Note:** This function appends passed data to existing values

### fn spec.service.withSessionAffinity

```ts
withSessionAffinity(sessionAffinity)
```

"SessionAffinity Service field."

### fn spec.service.withType

```ts
withType(type)
```

"Type is the Service type. One of `ClusterIP`, `NodePort` or `LoadBalancer`. If not defined, it defaults to `ClusterIP`."

## obj spec.service.metadata

"Metadata to be added to the Service metadata."

### fn spec.service.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.service.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.service.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.service.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.servicePorts

"ServicePorts is the list of additional named ports to be added to the Services created by the operator."

### fn spec.servicePorts.withName

```ts
withName(name)
```



### fn spec.servicePorts.withPort

```ts
withPort(port)
```



## obj spec.sidecarContainers

"SidecarContainers to be used in the Pod."

### fn spec.sidecarContainers.withArgs

```ts
withArgs(args)
```

"Args to be used in the Container."

### fn spec.sidecarContainers.withArgsMixin

```ts
withArgsMixin(args)
```

"Args to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.sidecarContainers.withCommand

```ts
withCommand(command)
```

"Command to be used in the Container."

### fn spec.sidecarContainers.withCommandMixin

```ts
withCommandMixin(command)
```

"Command to be used in the Container."

**Note:** This function appends passed data to existing values

### fn spec.sidecarContainers.withEnv

```ts
withEnv(env)
```

"Env represents the environment variables to be injected in a container."

### fn spec.sidecarContainers.withEnvMixin

```ts
withEnvMixin(env)
```

"Env represents the environment variables to be injected in a container."

**Note:** This function appends passed data to existing values

### fn spec.sidecarContainers.withImage

```ts
withImage(image)
```

"Image name to be used by the container. The supported format is `<image>:<tag>`."

### fn spec.sidecarContainers.withImagePullPolicy

```ts
withImagePullPolicy(imagePullPolicy)
```

"ImagePullPolicy is the image pull policy. One of `Always`, `Never` or `IfNotPresent`. If not defined, it defaults to `IfNotPresent`."

### fn spec.sidecarContainers.withName

```ts
withName(name)
```

"Name to be given to the container."

### fn spec.sidecarContainers.withVolumeMounts

```ts
withVolumeMounts(volumeMounts)
```

"VolumeMounts to be used in the Container."

### fn spec.sidecarContainers.withVolumeMountsMixin

```ts
withVolumeMountsMixin(volumeMounts)
```

"VolumeMounts to be used in the Container."

**Note:** This function appends passed data to existing values

## obj spec.sidecarContainers.env

"Env represents the environment variables to be injected in a container."

### fn spec.sidecarContainers.env.withName

```ts
withName(name)
```

"Name of the environment variable. Must be a C_IDENTIFIER."

### fn spec.sidecarContainers.env.withValue

```ts
withValue(value)
```



## obj spec.sidecarContainers.env.valueFrom

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#envvarsource-v1-core."

## obj spec.sidecarContainers.env.valueFrom.configMapKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#configmapkeyselector-v1-core."

### fn spec.sidecarContainers.env.valueFrom.configMapKeyRef.withKey

```ts
withKey(key)
```



### fn spec.sidecarContainers.env.valueFrom.configMapKeyRef.withName

```ts
withName(name)
```



## obj spec.sidecarContainers.env.valueFrom.fieldRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#objectfieldselector-v1-core."

### fn spec.sidecarContainers.env.valueFrom.fieldRef.withApiVersion

```ts
withApiVersion(apiVersion)
```



### fn spec.sidecarContainers.env.valueFrom.fieldRef.withFieldPath

```ts
withFieldPath(fieldPath)
```



## obj spec.sidecarContainers.env.valueFrom.secretKeyRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#secretkeyselector-v1-core."

### fn spec.sidecarContainers.env.valueFrom.secretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.sidecarContainers.env.valueFrom.secretKeyRef.withName

```ts
withName(name)
```



## obj spec.sidecarContainers.resources

"Resources describes the compute resource requirements."

### fn spec.sidecarContainers.resources.withLimits

```ts
withLimits(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.sidecarContainers.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

### fn spec.sidecarContainers.resources.withRequests

```ts
withRequests(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

### fn spec.sidecarContainers.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"ResourceList is a set of (resource name, quantity) pairs."

**Note:** This function appends passed data to existing values

## obj spec.sidecarContainers.volumeMounts

"VolumeMounts to be used in the Container."

### fn spec.sidecarContainers.volumeMounts.withMountPath

```ts
withMountPath(mountPath)
```



### fn spec.sidecarContainers.volumeMounts.withName

```ts
withName(name)
```

"This must match the Name of a Volume."

### fn spec.sidecarContainers.volumeMounts.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.sidecarContainers.volumeMounts.withSubPath

```ts
withSubPath(subPath)
```



## obj spec.startupProbe

"StartupProbe to be used in the Container."

### fn spec.startupProbe.withFailureThreshold

```ts
withFailureThreshold(failureThreshold)
```



### fn spec.startupProbe.withInitialDelaySeconds

```ts
withInitialDelaySeconds(initialDelaySeconds)
```



### fn spec.startupProbe.withPeriodSeconds

```ts
withPeriodSeconds(periodSeconds)
```



### fn spec.startupProbe.withSuccessThreshold

```ts
withSuccessThreshold(successThreshold)
```



### fn spec.startupProbe.withTimeoutSeconds

```ts
withTimeoutSeconds(timeoutSeconds)
```



## obj spec.startupProbe.exec

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#execaction-v1-core."

### fn spec.startupProbe.exec.withCommand

```ts
withCommand(command)
```



### fn spec.startupProbe.exec.withCommandMixin

```ts
withCommandMixin(command)
```



**Note:** This function appends passed data to existing values

## obj spec.startupProbe.httpGet

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#httpgetaction-v1-core."

### fn spec.startupProbe.httpGet.withHost

```ts
withHost(host)
```



### fn spec.startupProbe.httpGet.withPath

```ts
withPath(path)
```



### fn spec.startupProbe.httpGet.withPort

```ts
withPort(port)
```



### fn spec.startupProbe.httpGet.withScheme

```ts
withScheme(scheme)
```

"URIScheme identifies the scheme used for connection to a host for Get actions"

## obj spec.startupProbe.tcpSocket

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#tcpsocketaction-v1-core."

### fn spec.startupProbe.tcpSocket.withHost

```ts
withHost(host)
```



### fn spec.startupProbe.tcpSocket.withPort

```ts
withPort(port)
```



## obj spec.storage

"Storage defines the storage options to be used for provisioning the PVCs mounted by MariaDB."

### fn spec.storage.withEphemeral

```ts
withEphemeral(ephemeral)
```

"Ephemeral indicates whether to use ephemeral storage in the PVCs. It is only compatible with non HA MariaDBs."

### fn spec.storage.withResizeInUseVolumes

```ts
withResizeInUseVolumes(resizeInUseVolumes)
```

"ResizeInUseVolumes indicates whether the PVCs can be resized. The 'StorageClassName' used should have 'allowVolumeExpansion' set to 'true' to allow resizing.\nIt defaults to true."

### fn spec.storage.withSize

```ts
withSize(size)
```

"Size of the PVCs to be mounted by MariaDB. Required if not provided in 'VolumeClaimTemplate'. It supersedes the storage size specified in 'VolumeClaimTemplate'."

### fn spec.storage.withStorageClassName

```ts
withStorageClassName(storageClassName)
```

"StorageClassName to be used to provision the PVCS. It supersedes the 'StorageClassName' specified in 'VolumeClaimTemplate'.\nIf not provided, the default 'StorageClass' configured in the cluster is used."

### fn spec.storage.withWaitForVolumeResize

```ts
withWaitForVolumeResize(waitForVolumeResize)
```

"WaitForVolumeResize indicates whether to wait for the PVCs to be resized before marking the MariaDB object as ready. This will block other operations such as cluster recovery while the resize is in progress.\nIt defaults to true."

## obj spec.storage.volumeClaimTemplate

"VolumeClaimTemplate provides a template to define the PVCs."

### fn spec.storage.volumeClaimTemplate.withAccessModes

```ts
withAccessModes(accessModes)
```



### fn spec.storage.volumeClaimTemplate.withAccessModesMixin

```ts
withAccessModesMixin(accessModes)
```



**Note:** This function appends passed data to existing values

### fn spec.storage.volumeClaimTemplate.withStorageClassName

```ts
withStorageClassName(storageClassName)
```



## obj spec.storage.volumeClaimTemplate.metadata

"Metadata to be added to the PVC metadata."

### fn spec.storage.volumeClaimTemplate.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.storage.volumeClaimTemplate.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.storage.volumeClaimTemplate.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.storage.volumeClaimTemplate.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.storage.volumeClaimTemplate.resources

"VolumeResourceRequirements describes the storage resource requirements for a volume."

### fn spec.storage.volumeClaimTemplate.resources.withLimits

```ts
withLimits(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.storage.volumeClaimTemplate.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

### fn spec.storage.volumeClaimTemplate.resources.withRequests

```ts
withRequests(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.storage.volumeClaimTemplate.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

## obj spec.storage.volumeClaimTemplate.selector

"A label selector is a label query over a set of resources. The result of matchLabels and\nmatchExpressions are ANDed. An empty label selector matches all objects. A null\nlabel selector matches no objects."

### fn spec.storage.volumeClaimTemplate.selector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.storage.volumeClaimTemplate.selector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

**Note:** This function appends passed data to existing values

### fn spec.storage.volumeClaimTemplate.selector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

### fn spec.storage.volumeClaimTemplate.selector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

**Note:** This function appends passed data to existing values

## obj spec.storage.volumeClaimTemplate.selector.matchExpressions

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.storage.volumeClaimTemplate.selector.matchExpressions.withKey

```ts
withKey(key)
```

"key is the label key that the selector applies to."

### fn spec.storage.volumeClaimTemplate.selector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"operator represents a key's relationship to a set of values.\nValid operators are In, NotIn, Exists and DoesNotExist."

### fn spec.storage.volumeClaimTemplate.selector.matchExpressions.withValues

```ts
withValues(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

### fn spec.storage.volumeClaimTemplate.selector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

**Note:** This function appends passed data to existing values

## obj spec.tls

"TLS defines the PKI to be used with MariaDB."

### fn spec.tls.withEnabled

```ts
withEnabled(enabled)
```

"Enabled indicates whether TLS is enabled, determining if certificates should be issued and mounted to the MariaDB instance.\nIt is enabled by default."

### fn spec.tls.withGaleraSSTEnabled

```ts
withGaleraSSTEnabled(galeraSSTEnabled)
```

"GaleraSSTEnabled determines whether Galera SST connections should use TLS.\nIt disabled by default."

### fn spec.tls.withRequired

```ts
withRequired(required)
```

"Required specifies whether TLS must be enforced for all connections.\nUser TLS requirements take precedence over this.\nIt disabled by default."

## obj spec.tls.clientCASecretRef

"ClientCASecretRef is a reference to a Secret containing the client certificate authority keypair. It is used to establish trust and issue client certificates.\nOne of:\n- Secret containing both the 'ca.crt' and 'ca.key' keys. This allows you to bring your own CA to Kubernetes to issue certificates.\n- Secret containing only the 'ca.crt' in order to establish trust. In this case, either clientCertSecretRef or clientCertIssuerRef fields must be provided.\nIf not provided, a self-signed CA will be provisioned to issue the client certificate."

### fn spec.tls.clientCASecretRef.withName

```ts
withName(name)
```



## obj spec.tls.clientCertIssuerRef

"ClientCertIssuerRef is a reference to a cert-manager issuer object used to issue the client certificate. cert-manager must be installed previously in the cluster.\nIt is mutually exclusive with clientCertSecretRef.\nBy default, the Secret field 'ca.crt' provisioned by cert-manager will be added to the trust chain. A custom trust bundle may be specified via clientCASecretRef."

### fn spec.tls.clientCertIssuerRef.withGroup

```ts
withGroup(group)
```

"Group of the resource being referred to."

### fn spec.tls.clientCertIssuerRef.withKind

```ts
withKind(kind)
```

"Kind of the resource being referred to."

### fn spec.tls.clientCertIssuerRef.withName

```ts
withName(name)
```

"Name of the resource being referred to."

## obj spec.tls.clientCertSecretRef

"ClientCertSecretRef is a reference to a TLS Secret containing the client certificate.\nIt is mutually exclusive with clientCertIssuerRef."

### fn spec.tls.clientCertSecretRef.withName

```ts
withName(name)
```



## obj spec.tls.serverCASecretRef

"ServerCASecretRef is a reference to a Secret containing the server certificate authority keypair. It is used to establish trust and issue server certificates.\nOne of:\n- Secret containing both the 'ca.crt' and 'ca.key' keys. This allows you to bring your own CA to Kubernetes to issue certificates.\n- Secret containing only the 'ca.crt' in order to establish trust. In this case, either serverCertSecretRef or serverCertIssuerRef must be provided.\nIf not provided, a self-signed CA will be provisioned to issue the server certificate."

### fn spec.tls.serverCASecretRef.withName

```ts
withName(name)
```



## obj spec.tls.serverCertIssuerRef

"ServerCertIssuerRef is a reference to a cert-manager issuer object used to issue the server certificate. cert-manager must be installed previously in the cluster.\nIt is mutually exclusive with serverCertSecretRef.\nBy default, the Secret field 'ca.crt' provisioned by cert-manager will be added to the trust chain. A custom trust bundle may be specified via serverCASecretRef."

### fn spec.tls.serverCertIssuerRef.withGroup

```ts
withGroup(group)
```

"Group of the resource being referred to."

### fn spec.tls.serverCertIssuerRef.withKind

```ts
withKind(kind)
```

"Kind of the resource being referred to."

### fn spec.tls.serverCertIssuerRef.withName

```ts
withName(name)
```

"Name of the resource being referred to."

## obj spec.tls.serverCertSecretRef

"ServerCertSecretRef is a reference to a TLS Secret containing the server certificate.\nIt is mutually exclusive with serverCertIssuerRef."

### fn spec.tls.serverCertSecretRef.withName

```ts
withName(name)
```



## obj spec.tolerations

"Tolerations to be used in the Pod."

### fn spec.tolerations.withEffect

```ts
withEffect(effect)
```

"Effect indicates the taint effect to match. Empty means match all taint effects.\nWhen specified, allowed values are NoSchedule, PreferNoSchedule and NoExecute."

### fn spec.tolerations.withKey

```ts
withKey(key)
```

"Key is the taint key that the toleration applies to. Empty means match all taint keys.\nIf the key is empty, operator must be Exists; this combination means to match all values and all keys."

### fn spec.tolerations.withOperator

```ts
withOperator(operator)
```

"Operator represents a key's relationship to the value.\nValid operators are Exists and Equal. Defaults to Equal.\nExists is equivalent to wildcard for value, so that a pod can\ntolerate all taints of a particular category."

### fn spec.tolerations.withTolerationSeconds

```ts
withTolerationSeconds(tolerationSeconds)
```

"TolerationSeconds represents the period of time the toleration (which must be\nof effect NoExecute, otherwise this field is ignored) tolerates the taint. By default,\nit is not set, which means tolerate the taint forever (do not evict). Zero and\nnegative values will be treated as 0 (evict immediately) by the system."

### fn spec.tolerations.withValue

```ts
withValue(value)
```

"Value is the taint value the toleration matches to.\nIf the operator is Exists, the value should be empty, otherwise just a regular string."

## obj spec.topologySpreadConstraints

"TopologySpreadConstraints to be used in the Pod."

### fn spec.topologySpreadConstraints.withMatchLabelKeys

```ts
withMatchLabelKeys(matchLabelKeys)
```



### fn spec.topologySpreadConstraints.withMatchLabelKeysMixin

```ts
withMatchLabelKeysMixin(matchLabelKeys)
```



**Note:** This function appends passed data to existing values

### fn spec.topologySpreadConstraints.withMaxSkew

```ts
withMaxSkew(maxSkew)
```



### fn spec.topologySpreadConstraints.withMinDomains

```ts
withMinDomains(minDomains)
```



### fn spec.topologySpreadConstraints.withNodeAffinityPolicy

```ts
withNodeAffinityPolicy(nodeAffinityPolicy)
```

"NodeInclusionPolicy defines the type of node inclusion policy"

### fn spec.topologySpreadConstraints.withNodeTaintsPolicy

```ts
withNodeTaintsPolicy(nodeTaintsPolicy)
```

"NodeInclusionPolicy defines the type of node inclusion policy"

### fn spec.topologySpreadConstraints.withTopologyKey

```ts
withTopologyKey(topologyKey)
```



### fn spec.topologySpreadConstraints.withWhenUnsatisfiable

```ts
withWhenUnsatisfiable(whenUnsatisfiable)
```



## obj spec.topologySpreadConstraints.labelSelector

"A label selector is a label query over a set of resources. The result of matchLabels and\nmatchExpressions are ANDed. An empty label selector matches all objects. A null\nlabel selector matches no objects."

### fn spec.topologySpreadConstraints.labelSelector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.topologySpreadConstraints.labelSelector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

**Note:** This function appends passed data to existing values

### fn spec.topologySpreadConstraints.labelSelector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

### fn spec.topologySpreadConstraints.labelSelector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

**Note:** This function appends passed data to existing values

## obj spec.topologySpreadConstraints.labelSelector.matchExpressions

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.topologySpreadConstraints.labelSelector.matchExpressions.withKey

```ts
withKey(key)
```

"key is the label key that the selector applies to."

### fn spec.topologySpreadConstraints.labelSelector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"operator represents a key's relationship to a set of values.\nValid operators are In, NotIn, Exists and DoesNotExist."

### fn spec.topologySpreadConstraints.labelSelector.matchExpressions.withValues

```ts
withValues(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

### fn spec.topologySpreadConstraints.labelSelector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

**Note:** This function appends passed data to existing values

## obj spec.updateStrategy

"UpdateStrategy defines how a MariaDB resource is updated."

### fn spec.updateStrategy.withAutoUpdateDataPlane

```ts
withAutoUpdateDataPlane(autoUpdateDataPlane)
```

"AutoUpdateDataPlane indicates whether the Galera data-plane version (agent and init containers) should be automatically updated based on the operator version. It defaults to false.\nUpdating the operator will trigger updates on all the MariaDB instances that have this flag set to true. Thus, it is recommended to progressively set this flag after having updated the operator."

### fn spec.updateStrategy.withType

```ts
withType(type)
```

"Type defines the type of updates. One of `ReplicasFirstPrimaryLast`, `RollingUpdate` or `OnDelete`. If not defined, it defaults to `ReplicasFirstPrimaryLast`."

## obj spec.updateStrategy.rollingUpdate

"RollingUpdate defines parameters for the RollingUpdate type."

### fn spec.updateStrategy.rollingUpdate.withMaxUnavailable

```ts
withMaxUnavailable(maxUnavailable)
```

"The maximum number of pods that can be unavailable during the update.\nValue can be an absolute number (ex: 5) or a percentage of desired pods (ex: 10%).\nAbsolute number is calculated from percentage by rounding up. This can not be 0.\nDefaults to 1. This field is alpha-level and is only honored by servers that enable the\nMaxUnavailableStatefulSet feature. The field applies to all pods in the range 0 to\nReplicas-1. That means if there is any unavailable pod in the range 0 to Replicas-1, it\nwill be counted towards MaxUnavailable."

### fn spec.updateStrategy.rollingUpdate.withPartition

```ts
withPartition(partition)
```

"Partition indicates the ordinal at which the StatefulSet should be partitioned\nfor updates. During a rolling update, all pods from ordinal Replicas-1 to\nPartition are updated. All pods from ordinal Partition-1 to 0 remain untouched.\nThis is helpful in being able to do a canary based deployment. The default value is 0."

## obj spec.volumeMounts

"VolumeMounts to be used in the Container."

### fn spec.volumeMounts.withMountPath

```ts
withMountPath(mountPath)
```



### fn spec.volumeMounts.withName

```ts
withName(name)
```

"This must match the Name of a Volume."

### fn spec.volumeMounts.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.volumeMounts.withSubPath

```ts
withSubPath(subPath)
```



## obj spec.volumes

"Volumes to be used in the Pod."

### fn spec.volumes.withName

```ts
withName(name)
```



## obj spec.volumes.configMap

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#configmapvolumesource-v1-core."

### fn spec.volumes.configMap.withDefaultMode

```ts
withDefaultMode(defaultMode)
```



### fn spec.volumes.configMap.withName

```ts
withName(name)
```



## obj spec.volumes.csi

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#csivolumesource-v1-core."

### fn spec.volumes.csi.withDriver

```ts
withDriver(driver)
```



### fn spec.volumes.csi.withFsType

```ts
withFsType(fsType)
```



### fn spec.volumes.csi.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.volumes.csi.withVolumeAttributes

```ts
withVolumeAttributes(volumeAttributes)
```



### fn spec.volumes.csi.withVolumeAttributesMixin

```ts
withVolumeAttributesMixin(volumeAttributes)
```



**Note:** This function appends passed data to existing values

## obj spec.volumes.csi.nodePublishSecretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.volumes.csi.nodePublishSecretRef.withName

```ts
withName(name)
```



## obj spec.volumes.emptyDir

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#emptydirvolumesource-v1-core."

### fn spec.volumes.emptyDir.withMedium

```ts
withMedium(medium)
```

"StorageMedium defines ways that storage can be allocated to a volume."

### fn spec.volumes.emptyDir.withSizeLimit

```ts
withSizeLimit(sizeLimit)
```



## obj spec.volumes.hostPath

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#hostpathvolumesource-v1-core"

### fn spec.volumes.hostPath.withPath

```ts
withPath(path)
```



### fn spec.volumes.hostPath.withType

```ts
withType(type)
```



## obj spec.volumes.nfs

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nfsvolumesource-v1-core."

### fn spec.volumes.nfs.withPath

```ts
withPath(path)
```



### fn spec.volumes.nfs.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.volumes.nfs.withServer

```ts
withServer(server)
```



## obj spec.volumes.persistentVolumeClaim

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#persistentvolumeclaimvolumesource-v1-core."

### fn spec.volumes.persistentVolumeClaim.withClaimName

```ts
withClaimName(claimName)
```



### fn spec.volumes.persistentVolumeClaim.withReadOnly

```ts
withReadOnly(readOnly)
```



## obj spec.volumes.secret

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#secretvolumesource-v1-core."

### fn spec.volumes.secret.withDefaultMode

```ts
withDefaultMode(defaultMode)
```



### fn spec.volumes.secret.withSecretName

```ts
withSecretName(secretName)
```

