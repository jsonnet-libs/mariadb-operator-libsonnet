---
permalink: /25.10/k8s/v1alpha1/backup/
---

# k8s.v1alpha1.backup

"Backup is the Schema for the backups API. It is used to define backup jobs and its storage."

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
  * [`fn withBackoffLimit(backoffLimit)`](#fn-specwithbackofflimit)
  * [`fn withCompression(compression)`](#fn-specwithcompression)
  * [`fn withDatabases(databases)`](#fn-specwithdatabases)
  * [`fn withDatabasesMixin(databases)`](#fn-specwithdatabasesmixin)
  * [`fn withFailedJobsHistoryLimit(failedJobsHistoryLimit)`](#fn-specwithfailedjobshistorylimit)
  * [`fn withIgnoreGlobalPriv(ignoreGlobalPriv)`](#fn-specwithignoreglobalpriv)
  * [`fn withImagePullSecrets(imagePullSecrets)`](#fn-specwithimagepullsecrets)
  * [`fn withImagePullSecretsMixin(imagePullSecrets)`](#fn-specwithimagepullsecretsmixin)
  * [`fn withLogLevel(logLevel)`](#fn-specwithloglevel)
  * [`fn withMaxRetention(maxRetention)`](#fn-specwithmaxretention)
  * [`fn withNodeSelector(nodeSelector)`](#fn-specwithnodeselector)
  * [`fn withNodeSelectorMixin(nodeSelector)`](#fn-specwithnodeselectormixin)
  * [`fn withPriorityClassName(priorityClassName)`](#fn-specwithpriorityclassname)
  * [`fn withRestartPolicy(restartPolicy)`](#fn-specwithrestartpolicy)
  * [`fn withServiceAccountName(serviceAccountName)`](#fn-specwithserviceaccountname)
  * [`fn withSuccessfulJobsHistoryLimit(successfulJobsHistoryLimit)`](#fn-specwithsuccessfuljobshistorylimit)
  * [`fn withTimeZone(timeZone)`](#fn-specwithtimezone)
  * [`fn withTolerations(tolerations)`](#fn-specwithtolerations)
  * [`fn withTolerationsMixin(tolerations)`](#fn-specwithtolerationsmixin)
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
  * [`obj spec.imagePullSecrets`](#obj-specimagepullsecrets)
    * [`fn withName(name)`](#fn-specimagepullsecretswithname)
  * [`obj spec.inheritMetadata`](#obj-specinheritmetadata)
    * [`fn withAnnotations(annotations)`](#fn-specinheritmetadatawithannotations)
    * [`fn withAnnotationsMixin(annotations)`](#fn-specinheritmetadatawithannotationsmixin)
    * [`fn withLabels(labels)`](#fn-specinheritmetadatawithlabels)
    * [`fn withLabelsMixin(labels)`](#fn-specinheritmetadatawithlabelsmixin)
  * [`obj spec.mariaDbRef`](#obj-specmariadbref)
    * [`fn withKind(kind)`](#fn-specmariadbrefwithkind)
    * [`fn withName(name)`](#fn-specmariadbrefwithname)
    * [`fn withNamespace(namespace)`](#fn-specmariadbrefwithnamespace)
    * [`fn withWaitForIt(waitForIt)`](#fn-specmariadbrefwithwaitforit)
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
  * [`obj spec.resources`](#obj-specresources)
    * [`fn withLimits(limits)`](#fn-specresourceswithlimits)
    * [`fn withLimitsMixin(limits)`](#fn-specresourceswithlimitsmixin)
    * [`fn withRequests(requests)`](#fn-specresourceswithrequests)
    * [`fn withRequestsMixin(requests)`](#fn-specresourceswithrequestsmixin)
  * [`obj spec.schedule`](#obj-specschedule)
    * [`fn withCron(cron)`](#fn-specschedulewithcron)
    * [`fn withSuspend(suspend)`](#fn-specschedulewithsuspend)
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
  * [`obj spec.stagingStorage`](#obj-specstagingstorage)
    * [`obj spec.stagingStorage.persistentVolumeClaim`](#obj-specstagingstoragepersistentvolumeclaim)
      * [`fn withAccessModes(accessModes)`](#fn-specstagingstoragepersistentvolumeclaimwithaccessmodes)
      * [`fn withAccessModesMixin(accessModes)`](#fn-specstagingstoragepersistentvolumeclaimwithaccessmodesmixin)
      * [`fn withStorageClassName(storageClassName)`](#fn-specstagingstoragepersistentvolumeclaimwithstorageclassname)
      * [`obj spec.stagingStorage.persistentVolumeClaim.resources`](#obj-specstagingstoragepersistentvolumeclaimresources)
        * [`fn withLimits(limits)`](#fn-specstagingstoragepersistentvolumeclaimresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specstagingstoragepersistentvolumeclaimresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specstagingstoragepersistentvolumeclaimresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specstagingstoragepersistentvolumeclaimresourceswithrequestsmixin)
      * [`obj spec.stagingStorage.persistentVolumeClaim.selector`](#obj-specstagingstoragepersistentvolumeclaimselector)
        * [`fn withMatchExpressions(matchExpressions)`](#fn-specstagingstoragepersistentvolumeclaimselectorwithmatchexpressions)
        * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specstagingstoragepersistentvolumeclaimselectorwithmatchexpressionsmixin)
        * [`fn withMatchLabels(matchLabels)`](#fn-specstagingstoragepersistentvolumeclaimselectorwithmatchlabels)
        * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specstagingstoragepersistentvolumeclaimselectorwithmatchlabelsmixin)
        * [`obj spec.stagingStorage.persistentVolumeClaim.selector.matchExpressions`](#obj-specstagingstoragepersistentvolumeclaimselectormatchexpressions)
          * [`fn withKey(key)`](#fn-specstagingstoragepersistentvolumeclaimselectormatchexpressionswithkey)
          * [`fn withOperator(operator)`](#fn-specstagingstoragepersistentvolumeclaimselectormatchexpressionswithoperator)
          * [`fn withValues(values)`](#fn-specstagingstoragepersistentvolumeclaimselectormatchexpressionswithvalues)
          * [`fn withValuesMixin(values)`](#fn-specstagingstoragepersistentvolumeclaimselectormatchexpressionswithvaluesmixin)
    * [`obj spec.stagingStorage.volume`](#obj-specstagingstoragevolume)
      * [`obj spec.stagingStorage.volume.csi`](#obj-specstagingstoragevolumecsi)
        * [`fn withDriver(driver)`](#fn-specstagingstoragevolumecsiwithdriver)
        * [`fn withFsType(fsType)`](#fn-specstagingstoragevolumecsiwithfstype)
        * [`fn withReadOnly(readOnly)`](#fn-specstagingstoragevolumecsiwithreadonly)
        * [`fn withVolumeAttributes(volumeAttributes)`](#fn-specstagingstoragevolumecsiwithvolumeattributes)
        * [`fn withVolumeAttributesMixin(volumeAttributes)`](#fn-specstagingstoragevolumecsiwithvolumeattributesmixin)
        * [`obj spec.stagingStorage.volume.csi.nodePublishSecretRef`](#obj-specstagingstoragevolumecsinodepublishsecretref)
          * [`fn withName(name)`](#fn-specstagingstoragevolumecsinodepublishsecretrefwithname)
      * [`obj spec.stagingStorage.volume.emptyDir`](#obj-specstagingstoragevolumeemptydir)
        * [`fn withMedium(medium)`](#fn-specstagingstoragevolumeemptydirwithmedium)
        * [`fn withSizeLimit(sizeLimit)`](#fn-specstagingstoragevolumeemptydirwithsizelimit)
      * [`obj spec.stagingStorage.volume.hostPath`](#obj-specstagingstoragevolumehostpath)
        * [`fn withPath(path)`](#fn-specstagingstoragevolumehostpathwithpath)
        * [`fn withType(type)`](#fn-specstagingstoragevolumehostpathwithtype)
      * [`obj spec.stagingStorage.volume.nfs`](#obj-specstagingstoragevolumenfs)
        * [`fn withPath(path)`](#fn-specstagingstoragevolumenfswithpath)
        * [`fn withReadOnly(readOnly)`](#fn-specstagingstoragevolumenfswithreadonly)
        * [`fn withServer(server)`](#fn-specstagingstoragevolumenfswithserver)
      * [`obj spec.stagingStorage.volume.persistentVolumeClaim`](#obj-specstagingstoragevolumepersistentvolumeclaim)
        * [`fn withClaimName(claimName)`](#fn-specstagingstoragevolumepersistentvolumeclaimwithclaimname)
        * [`fn withReadOnly(readOnly)`](#fn-specstagingstoragevolumepersistentvolumeclaimwithreadonly)
  * [`obj spec.storage`](#obj-specstorage)
    * [`obj spec.storage.persistentVolumeClaim`](#obj-specstoragepersistentvolumeclaim)
      * [`fn withAccessModes(accessModes)`](#fn-specstoragepersistentvolumeclaimwithaccessmodes)
      * [`fn withAccessModesMixin(accessModes)`](#fn-specstoragepersistentvolumeclaimwithaccessmodesmixin)
      * [`fn withStorageClassName(storageClassName)`](#fn-specstoragepersistentvolumeclaimwithstorageclassname)
      * [`obj spec.storage.persistentVolumeClaim.resources`](#obj-specstoragepersistentvolumeclaimresources)
        * [`fn withLimits(limits)`](#fn-specstoragepersistentvolumeclaimresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specstoragepersistentvolumeclaimresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specstoragepersistentvolumeclaimresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specstoragepersistentvolumeclaimresourceswithrequestsmixin)
      * [`obj spec.storage.persistentVolumeClaim.selector`](#obj-specstoragepersistentvolumeclaimselector)
        * [`fn withMatchExpressions(matchExpressions)`](#fn-specstoragepersistentvolumeclaimselectorwithmatchexpressions)
        * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specstoragepersistentvolumeclaimselectorwithmatchexpressionsmixin)
        * [`fn withMatchLabels(matchLabels)`](#fn-specstoragepersistentvolumeclaimselectorwithmatchlabels)
        * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specstoragepersistentvolumeclaimselectorwithmatchlabelsmixin)
        * [`obj spec.storage.persistentVolumeClaim.selector.matchExpressions`](#obj-specstoragepersistentvolumeclaimselectormatchexpressions)
          * [`fn withKey(key)`](#fn-specstoragepersistentvolumeclaimselectormatchexpressionswithkey)
          * [`fn withOperator(operator)`](#fn-specstoragepersistentvolumeclaimselectormatchexpressionswithoperator)
          * [`fn withValues(values)`](#fn-specstoragepersistentvolumeclaimselectormatchexpressionswithvalues)
          * [`fn withValuesMixin(values)`](#fn-specstoragepersistentvolumeclaimselectormatchexpressionswithvaluesmixin)
    * [`obj spec.storage.s3`](#obj-specstorages3)
      * [`fn withBucket(bucket)`](#fn-specstorages3withbucket)
      * [`fn withEndpoint(endpoint)`](#fn-specstorages3withendpoint)
      * [`fn withPrefix(prefix)`](#fn-specstorages3withprefix)
      * [`fn withRegion(region)`](#fn-specstorages3withregion)
      * [`obj spec.storage.s3.accessKeyIdSecretKeyRef`](#obj-specstorages3accesskeyidsecretkeyref)
        * [`fn withKey(key)`](#fn-specstorages3accesskeyidsecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specstorages3accesskeyidsecretkeyrefwithname)
      * [`obj spec.storage.s3.secretAccessKeySecretKeyRef`](#obj-specstorages3secretaccesskeysecretkeyref)
        * [`fn withKey(key)`](#fn-specstorages3secretaccesskeysecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specstorages3secretaccesskeysecretkeyrefwithname)
      * [`obj spec.storage.s3.sessionTokenSecretKeyRef`](#obj-specstorages3sessiontokensecretkeyref)
        * [`fn withKey(key)`](#fn-specstorages3sessiontokensecretkeyrefwithkey)
        * [`fn withName(name)`](#fn-specstorages3sessiontokensecretkeyrefwithname)
      * [`obj spec.storage.s3.tls`](#obj-specstorages3tls)
        * [`fn withEnabled(enabled)`](#fn-specstorages3tlswithenabled)
        * [`obj spec.storage.s3.tls.caSecretKeyRef`](#obj-specstorages3tlscasecretkeyref)
          * [`fn withKey(key)`](#fn-specstorages3tlscasecretkeyrefwithkey)
          * [`fn withName(name)`](#fn-specstorages3tlscasecretkeyrefwithname)
    * [`obj spec.storage.volume`](#obj-specstoragevolume)
      * [`obj spec.storage.volume.csi`](#obj-specstoragevolumecsi)
        * [`fn withDriver(driver)`](#fn-specstoragevolumecsiwithdriver)
        * [`fn withFsType(fsType)`](#fn-specstoragevolumecsiwithfstype)
        * [`fn withReadOnly(readOnly)`](#fn-specstoragevolumecsiwithreadonly)
        * [`fn withVolumeAttributes(volumeAttributes)`](#fn-specstoragevolumecsiwithvolumeattributes)
        * [`fn withVolumeAttributesMixin(volumeAttributes)`](#fn-specstoragevolumecsiwithvolumeattributesmixin)
        * [`obj spec.storage.volume.csi.nodePublishSecretRef`](#obj-specstoragevolumecsinodepublishsecretref)
          * [`fn withName(name)`](#fn-specstoragevolumecsinodepublishsecretrefwithname)
      * [`obj spec.storage.volume.emptyDir`](#obj-specstoragevolumeemptydir)
        * [`fn withMedium(medium)`](#fn-specstoragevolumeemptydirwithmedium)
        * [`fn withSizeLimit(sizeLimit)`](#fn-specstoragevolumeemptydirwithsizelimit)
      * [`obj spec.storage.volume.hostPath`](#obj-specstoragevolumehostpath)
        * [`fn withPath(path)`](#fn-specstoragevolumehostpathwithpath)
        * [`fn withType(type)`](#fn-specstoragevolumehostpathwithtype)
      * [`obj spec.storage.volume.nfs`](#obj-specstoragevolumenfs)
        * [`fn withPath(path)`](#fn-specstoragevolumenfswithpath)
        * [`fn withReadOnly(readOnly)`](#fn-specstoragevolumenfswithreadonly)
        * [`fn withServer(server)`](#fn-specstoragevolumenfswithserver)
      * [`obj spec.storage.volume.persistentVolumeClaim`](#obj-specstoragevolumepersistentvolumeclaim)
        * [`fn withClaimName(claimName)`](#fn-specstoragevolumepersistentvolumeclaimwithclaimname)
        * [`fn withReadOnly(readOnly)`](#fn-specstoragevolumepersistentvolumeclaimwithreadonly)
  * [`obj spec.tolerations`](#obj-spectolerations)
    * [`fn withEffect(effect)`](#fn-spectolerationswitheffect)
    * [`fn withKey(key)`](#fn-spectolerationswithkey)
    * [`fn withOperator(operator)`](#fn-spectolerationswithoperator)
    * [`fn withTolerationSeconds(tolerationSeconds)`](#fn-spectolerationswithtolerationseconds)
    * [`fn withValue(value)`](#fn-spectolerationswithvalue)

## Fields

### fn new

```ts
new(name)
```

new returns an instance of Backup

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

"BackupSpec defines the desired state of Backup"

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

### fn spec.withBackoffLimit

```ts
withBackoffLimit(backoffLimit)
```

"BackoffLimit defines the maximum number of attempts to successfully take a Backup."

### fn spec.withCompression

```ts
withCompression(compression)
```

"Compression algorithm to be used in the Backup."

### fn spec.withDatabases

```ts
withDatabases(databases)
```

"Databases defines the logical databases to be backed up. If not provided, all databases are backed up."

### fn spec.withDatabasesMixin

```ts
withDatabasesMixin(databases)
```

"Databases defines the logical databases to be backed up. If not provided, all databases are backed up."

**Note:** This function appends passed data to existing values

### fn spec.withFailedJobsHistoryLimit

```ts
withFailedJobsHistoryLimit(failedJobsHistoryLimit)
```

"FailedJobsHistoryLimit defines the maximum number of failed Jobs to be displayed."

### fn spec.withIgnoreGlobalPriv

```ts
withIgnoreGlobalPriv(ignoreGlobalPriv)
```

"IgnoreGlobalPriv indicates to ignore the mysql.global_priv in backups.\nIf not provided, it will default to true when the referred MariaDB instance has Galera enabled and otherwise to false.\nSee: https://github.com/mariadb-operator/mariadb-operator/issues/556"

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

### fn spec.withLogLevel

```ts
withLogLevel(logLevel)
```

"LogLevel to be used n the Backup Job. It defaults to 'info'."

### fn spec.withMaxRetention

```ts
withMaxRetention(maxRetention)
```

"MaxRetention defines the retention policy for backups. Old backups will be cleaned up by the Backup Job.\nIt defaults to 30 days."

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

### fn spec.withPriorityClassName

```ts
withPriorityClassName(priorityClassName)
```

"PriorityClassName to be used in the Pod."

### fn spec.withRestartPolicy

```ts
withRestartPolicy(restartPolicy)
```

"RestartPolicy to be added to the Backup Pod."

### fn spec.withServiceAccountName

```ts
withServiceAccountName(serviceAccountName)
```

"ServiceAccountName is the name of the ServiceAccount to be used by the Pods."

### fn spec.withSuccessfulJobsHistoryLimit

```ts
withSuccessfulJobsHistoryLimit(successfulJobsHistoryLimit)
```

"SuccessfulJobsHistoryLimit defines the maximum number of successful Jobs to be displayed."

### fn spec.withTimeZone

```ts
withTimeZone(timeZone)
```

"TimeZone defines the timezone associated with the cron expression."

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

## obj spec.mariaDbRef

"MariaDBRef is a reference to a MariaDB object."

### fn spec.mariaDbRef.withKind

```ts
withKind(kind)
```

"Kind of the referent."

### fn spec.mariaDbRef.withName

```ts
withName(name)
```



### fn spec.mariaDbRef.withNamespace

```ts
withNamespace(namespace)
```



### fn spec.mariaDbRef.withWaitForIt

```ts
withWaitForIt(waitForIt)
```

"WaitForIt indicates whether the controller using this reference should wait for MariaDB to be ready."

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

## obj spec.schedule

"Schedule defines when the Backup will be taken."

### fn spec.schedule.withCron

```ts
withCron(cron)
```

"Cron is a cron expression that defines the schedule."

### fn spec.schedule.withSuspend

```ts
withSuspend(suspend)
```

"Suspend defines whether the schedule is active or not."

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

## obj spec.stagingStorage

"StagingStorage defines the temporary storage used to keep external backups (i.e. S3) while they are being processed.\nIt defaults to an emptyDir volume, meaning that the backups will be temporarily stored in the node where the Backup Job is scheduled.\nThe staging area gets cleaned up after each backup is completed, consider this for sizing it appropriately."

## obj spec.stagingStorage.persistentVolumeClaim

"PersistentVolumeClaim is a Kubernetes PVC specification."

### fn spec.stagingStorage.persistentVolumeClaim.withAccessModes

```ts
withAccessModes(accessModes)
```



### fn spec.stagingStorage.persistentVolumeClaim.withAccessModesMixin

```ts
withAccessModesMixin(accessModes)
```



**Note:** This function appends passed data to existing values

### fn spec.stagingStorage.persistentVolumeClaim.withStorageClassName

```ts
withStorageClassName(storageClassName)
```



## obj spec.stagingStorage.persistentVolumeClaim.resources

"VolumeResourceRequirements describes the storage resource requirements for a volume."

### fn spec.stagingStorage.persistentVolumeClaim.resources.withLimits

```ts
withLimits(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.stagingStorage.persistentVolumeClaim.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

### fn spec.stagingStorage.persistentVolumeClaim.resources.withRequests

```ts
withRequests(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.stagingStorage.persistentVolumeClaim.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

## obj spec.stagingStorage.persistentVolumeClaim.selector

"A label selector is a label query over a set of resources. The result of matchLabels and\nmatchExpressions are ANDed. An empty label selector matches all objects. A null\nlabel selector matches no objects."

### fn spec.stagingStorage.persistentVolumeClaim.selector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.stagingStorage.persistentVolumeClaim.selector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

**Note:** This function appends passed data to existing values

### fn spec.stagingStorage.persistentVolumeClaim.selector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

### fn spec.stagingStorage.persistentVolumeClaim.selector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

**Note:** This function appends passed data to existing values

## obj spec.stagingStorage.persistentVolumeClaim.selector.matchExpressions

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.stagingStorage.persistentVolumeClaim.selector.matchExpressions.withKey

```ts
withKey(key)
```

"key is the label key that the selector applies to."

### fn spec.stagingStorage.persistentVolumeClaim.selector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"operator represents a key's relationship to a set of values.\nValid operators are In, NotIn, Exists and DoesNotExist."

### fn spec.stagingStorage.persistentVolumeClaim.selector.matchExpressions.withValues

```ts
withValues(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

### fn spec.stagingStorage.persistentVolumeClaim.selector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

**Note:** This function appends passed data to existing values

## obj spec.stagingStorage.volume

"Volume is a Kubernetes volume specification."

## obj spec.stagingStorage.volume.csi

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#csivolumesource-v1-core."

### fn spec.stagingStorage.volume.csi.withDriver

```ts
withDriver(driver)
```



### fn spec.stagingStorage.volume.csi.withFsType

```ts
withFsType(fsType)
```



### fn spec.stagingStorage.volume.csi.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.stagingStorage.volume.csi.withVolumeAttributes

```ts
withVolumeAttributes(volumeAttributes)
```



### fn spec.stagingStorage.volume.csi.withVolumeAttributesMixin

```ts
withVolumeAttributesMixin(volumeAttributes)
```



**Note:** This function appends passed data to existing values

## obj spec.stagingStorage.volume.csi.nodePublishSecretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.stagingStorage.volume.csi.nodePublishSecretRef.withName

```ts
withName(name)
```



## obj spec.stagingStorage.volume.emptyDir

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#emptydirvolumesource-v1-core."

### fn spec.stagingStorage.volume.emptyDir.withMedium

```ts
withMedium(medium)
```

"StorageMedium defines ways that storage can be allocated to a volume."

### fn spec.stagingStorage.volume.emptyDir.withSizeLimit

```ts
withSizeLimit(sizeLimit)
```



## obj spec.stagingStorage.volume.hostPath

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#hostpathvolumesource-v1-core"

### fn spec.stagingStorage.volume.hostPath.withPath

```ts
withPath(path)
```



### fn spec.stagingStorage.volume.hostPath.withType

```ts
withType(type)
```



## obj spec.stagingStorage.volume.nfs

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nfsvolumesource-v1-core."

### fn spec.stagingStorage.volume.nfs.withPath

```ts
withPath(path)
```



### fn spec.stagingStorage.volume.nfs.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.stagingStorage.volume.nfs.withServer

```ts
withServer(server)
```



## obj spec.stagingStorage.volume.persistentVolumeClaim

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#persistentvolumeclaimvolumesource-v1-core."

### fn spec.stagingStorage.volume.persistentVolumeClaim.withClaimName

```ts
withClaimName(claimName)
```



### fn spec.stagingStorage.volume.persistentVolumeClaim.withReadOnly

```ts
withReadOnly(readOnly)
```



## obj spec.storage

"Storage defines the final storage for backups."

## obj spec.storage.persistentVolumeClaim

"PersistentVolumeClaim is a Kubernetes PVC specification."

### fn spec.storage.persistentVolumeClaim.withAccessModes

```ts
withAccessModes(accessModes)
```



### fn spec.storage.persistentVolumeClaim.withAccessModesMixin

```ts
withAccessModesMixin(accessModes)
```



**Note:** This function appends passed data to existing values

### fn spec.storage.persistentVolumeClaim.withStorageClassName

```ts
withStorageClassName(storageClassName)
```



## obj spec.storage.persistentVolumeClaim.resources

"VolumeResourceRequirements describes the storage resource requirements for a volume."

### fn spec.storage.persistentVolumeClaim.resources.withLimits

```ts
withLimits(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.storage.persistentVolumeClaim.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

### fn spec.storage.persistentVolumeClaim.resources.withRequests

```ts
withRequests(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.storage.persistentVolumeClaim.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

## obj spec.storage.persistentVolumeClaim.selector

"A label selector is a label query over a set of resources. The result of matchLabels and\nmatchExpressions are ANDed. An empty label selector matches all objects. A null\nlabel selector matches no objects."

### fn spec.storage.persistentVolumeClaim.selector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.storage.persistentVolumeClaim.selector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

**Note:** This function appends passed data to existing values

### fn spec.storage.persistentVolumeClaim.selector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

### fn spec.storage.persistentVolumeClaim.selector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

**Note:** This function appends passed data to existing values

## obj spec.storage.persistentVolumeClaim.selector.matchExpressions

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.storage.persistentVolumeClaim.selector.matchExpressions.withKey

```ts
withKey(key)
```

"key is the label key that the selector applies to."

### fn spec.storage.persistentVolumeClaim.selector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"operator represents a key's relationship to a set of values.\nValid operators are In, NotIn, Exists and DoesNotExist."

### fn spec.storage.persistentVolumeClaim.selector.matchExpressions.withValues

```ts
withValues(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

### fn spec.storage.persistentVolumeClaim.selector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

**Note:** This function appends passed data to existing values

## obj spec.storage.s3

"S3 defines the configuration to store backups in a S3 compatible storage."

### fn spec.storage.s3.withBucket

```ts
withBucket(bucket)
```

"Bucket is the name Name of the bucket to store backups."

### fn spec.storage.s3.withEndpoint

```ts
withEndpoint(endpoint)
```

"Endpoint is the S3 API endpoint without scheme."

### fn spec.storage.s3.withPrefix

```ts
withPrefix(prefix)
```

"Prefix indicates a folder/subfolder in the bucket. For example: mariadb/ or mariadb/backups. A trailing slash '/' is added if not provided."

### fn spec.storage.s3.withRegion

```ts
withRegion(region)
```

"Region is the S3 region name to use."

## obj spec.storage.s3.accessKeyIdSecretKeyRef

"AccessKeyIdSecretKeyRef is a reference to a Secret key containing the S3 access key id."

### fn spec.storage.s3.accessKeyIdSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.storage.s3.accessKeyIdSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.storage.s3.secretAccessKeySecretKeyRef

"AccessKeyIdSecretKeyRef is a reference to a Secret key containing the S3 secret key."

### fn spec.storage.s3.secretAccessKeySecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.storage.s3.secretAccessKeySecretKeyRef.withName

```ts
withName(name)
```



## obj spec.storage.s3.sessionTokenSecretKeyRef

"SessionTokenSecretKeyRef is a reference to a Secret key containing the S3 session token."

### fn spec.storage.s3.sessionTokenSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.storage.s3.sessionTokenSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.storage.s3.tls

"TLS provides the configuration required to establish TLS connections with S3."

### fn spec.storage.s3.tls.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable TLS."

## obj spec.storage.s3.tls.caSecretKeyRef

"CASecretKeyRef is a reference to a Secret key containing a CA bundle in PEM format used to establish TLS connections with S3.\nBy default, the system trust chain will be used, but you can use this field to add more CAs to the bundle."

### fn spec.storage.s3.tls.caSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.storage.s3.tls.caSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.storage.volume

"Volume is a Kubernetes volume specification."

## obj spec.storage.volume.csi

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#csivolumesource-v1-core."

### fn spec.storage.volume.csi.withDriver

```ts
withDriver(driver)
```



### fn spec.storage.volume.csi.withFsType

```ts
withFsType(fsType)
```



### fn spec.storage.volume.csi.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.storage.volume.csi.withVolumeAttributes

```ts
withVolumeAttributes(volumeAttributes)
```



### fn spec.storage.volume.csi.withVolumeAttributesMixin

```ts
withVolumeAttributesMixin(volumeAttributes)
```



**Note:** This function appends passed data to existing values

## obj spec.storage.volume.csi.nodePublishSecretRef

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#localobjectreference-v1-core."

### fn spec.storage.volume.csi.nodePublishSecretRef.withName

```ts
withName(name)
```



## obj spec.storage.volume.emptyDir

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#emptydirvolumesource-v1-core."

### fn spec.storage.volume.emptyDir.withMedium

```ts
withMedium(medium)
```

"StorageMedium defines ways that storage can be allocated to a volume."

### fn spec.storage.volume.emptyDir.withSizeLimit

```ts
withSizeLimit(sizeLimit)
```



## obj spec.storage.volume.hostPath

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#hostpathvolumesource-v1-core"

### fn spec.storage.volume.hostPath.withPath

```ts
withPath(path)
```



### fn spec.storage.volume.hostPath.withType

```ts
withType(type)
```



## obj spec.storage.volume.nfs

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#nfsvolumesource-v1-core."

### fn spec.storage.volume.nfs.withPath

```ts
withPath(path)
```



### fn spec.storage.volume.nfs.withReadOnly

```ts
withReadOnly(readOnly)
```



### fn spec.storage.volume.nfs.withServer

```ts
withServer(server)
```



## obj spec.storage.volume.persistentVolumeClaim

"Refer to the Kubernetes docs: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.34/#persistentvolumeclaimvolumesource-v1-core."

### fn spec.storage.volume.persistentVolumeClaim.withClaimName

```ts
withClaimName(claimName)
```



### fn spec.storage.volume.persistentVolumeClaim.withReadOnly

```ts
withReadOnly(readOnly)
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