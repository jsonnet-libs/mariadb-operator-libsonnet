---
permalink: /25.10/k8s/v1alpha1/maxScale/
---

# k8s.v1alpha1.maxScale

"MaxScale is the Schema for the maxscales API. It is used to define MaxScale clusters."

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
  * [`fn withEnv(env)`](#fn-specwithenv)
  * [`fn withEnvFrom(envFrom)`](#fn-specwithenvfrom)
  * [`fn withEnvFromMixin(envFrom)`](#fn-specwithenvfrommixin)
  * [`fn withEnvMixin(env)`](#fn-specwithenvmixin)
  * [`fn withImage(image)`](#fn-specwithimage)
  * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specwithimagepullpolicy)
  * [`fn withImagePullSecrets(imagePullSecrets)`](#fn-specwithimagepullsecrets)
  * [`fn withImagePullSecretsMixin(imagePullSecrets)`](#fn-specwithimagepullsecretsmixin)
  * [`fn withNodeSelector(nodeSelector)`](#fn-specwithnodeselector)
  * [`fn withNodeSelectorMixin(nodeSelector)`](#fn-specwithnodeselectormixin)
  * [`fn withPrimaryServer(primaryServer)`](#fn-specwithprimaryserver)
  * [`fn withPriorityClassName(priorityClassName)`](#fn-specwithpriorityclassname)
  * [`fn withReplicas(replicas)`](#fn-specwithreplicas)
  * [`fn withRequeueInterval(requeueInterval)`](#fn-specwithrequeueinterval)
  * [`fn withServers(servers)`](#fn-specwithservers)
  * [`fn withServersMixin(servers)`](#fn-specwithserversmixin)
  * [`fn withServiceAccountName(serviceAccountName)`](#fn-specwithserviceaccountname)
  * [`fn withServices(services)`](#fn-specwithservices)
  * [`fn withServicesMixin(services)`](#fn-specwithservicesmixin)
  * [`fn withSuspend(suspend)`](#fn-specwithsuspend)
  * [`fn withTolerations(tolerations)`](#fn-specwithtolerations)
  * [`fn withTolerationsMixin(tolerations)`](#fn-specwithtolerationsmixin)
  * [`fn withTopologySpreadConstraints(topologySpreadConstraints)`](#fn-specwithtopologyspreadconstraints)
  * [`fn withTopologySpreadConstraintsMixin(topologySpreadConstraints)`](#fn-specwithtopologyspreadconstraintsmixin)
  * [`fn withVolumeMounts(volumeMounts)`](#fn-specwithvolumemounts)
  * [`fn withVolumeMountsMixin(volumeMounts)`](#fn-specwithvolumemountsmixin)
  * [`obj spec.admin`](#obj-specadmin)
    * [`fn withGuiEnabled(guiEnabled)`](#fn-specadminwithguienabled)
    * [`fn withPort(port)`](#fn-specadminwithport)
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
  * [`obj spec.auth`](#obj-specauth)
    * [`fn withAdminUsername(adminUsername)`](#fn-specauthwithadminusername)
    * [`fn withClientMaxConnections(clientMaxConnections)`](#fn-specauthwithclientmaxconnections)
    * [`fn withClientUsername(clientUsername)`](#fn-specauthwithclientusername)
    * [`fn withDeleteDefaultAdmin(deleteDefaultAdmin)`](#fn-specauthwithdeletedefaultadmin)
    * [`fn withGenerate(generate)`](#fn-specauthwithgenerate)
    * [`fn withMetricsUsername(metricsUsername)`](#fn-specauthwithmetricsusername)
    * [`fn withMonitorMaxConnections(monitorMaxConnections)`](#fn-specauthwithmonitormaxconnections)
    * [`fn withMonitorUsername(monitorUsername)`](#fn-specauthwithmonitorusername)
    * [`fn withServerMaxConnections(serverMaxConnections)`](#fn-specauthwithservermaxconnections)
    * [`fn withServerUsername(serverUsername)`](#fn-specauthwithserverusername)
    * [`fn withSyncMaxConnections(syncMaxConnections)`](#fn-specauthwithsyncmaxconnections)
    * [`fn withSyncUsername(syncUsername)`](#fn-specauthwithsyncusername)
    * [`obj spec.auth.adminPasswordSecretKeyRef`](#obj-specauthadminpasswordsecretkeyref)
      * [`fn withGenerate(generate)`](#fn-specauthadminpasswordsecretkeyrefwithgenerate)
      * [`fn withKey(key)`](#fn-specauthadminpasswordsecretkeyrefwithkey)
      * [`fn withName(name)`](#fn-specauthadminpasswordsecretkeyrefwithname)
    * [`obj spec.auth.clientPasswordSecretKeyRef`](#obj-specauthclientpasswordsecretkeyref)
      * [`fn withGenerate(generate)`](#fn-specauthclientpasswordsecretkeyrefwithgenerate)
      * [`fn withKey(key)`](#fn-specauthclientpasswordsecretkeyrefwithkey)
      * [`fn withName(name)`](#fn-specauthclientpasswordsecretkeyrefwithname)
    * [`obj spec.auth.metricsPasswordSecretKeyRef`](#obj-specauthmetricspasswordsecretkeyref)
      * [`fn withGenerate(generate)`](#fn-specauthmetricspasswordsecretkeyrefwithgenerate)
      * [`fn withKey(key)`](#fn-specauthmetricspasswordsecretkeyrefwithkey)
      * [`fn withName(name)`](#fn-specauthmetricspasswordsecretkeyrefwithname)
    * [`obj spec.auth.monitorPasswordSecretKeyRef`](#obj-specauthmonitorpasswordsecretkeyref)
      * [`fn withGenerate(generate)`](#fn-specauthmonitorpasswordsecretkeyrefwithgenerate)
      * [`fn withKey(key)`](#fn-specauthmonitorpasswordsecretkeyrefwithkey)
      * [`fn withName(name)`](#fn-specauthmonitorpasswordsecretkeyrefwithname)
    * [`obj spec.auth.serverPasswordSecretKeyRef`](#obj-specauthserverpasswordsecretkeyref)
      * [`fn withGenerate(generate)`](#fn-specauthserverpasswordsecretkeyrefwithgenerate)
      * [`fn withKey(key)`](#fn-specauthserverpasswordsecretkeyrefwithkey)
      * [`fn withName(name)`](#fn-specauthserverpasswordsecretkeyrefwithname)
    * [`obj spec.auth.syncPasswordSecretKeyRef`](#obj-specauthsyncpasswordsecretkeyref)
      * [`fn withGenerate(generate)`](#fn-specauthsyncpasswordsecretkeyrefwithgenerate)
      * [`fn withKey(key)`](#fn-specauthsyncpasswordsecretkeyrefwithkey)
      * [`fn withName(name)`](#fn-specauthsyncpasswordsecretkeyrefwithname)
  * [`obj spec.config`](#obj-specconfig)
    * [`fn withParams(params)`](#fn-specconfigwithparams)
    * [`fn withParamsMixin(params)`](#fn-specconfigwithparamsmixin)
    * [`obj spec.config.sync`](#obj-specconfigsync)
      * [`fn withDatabase(database)`](#fn-specconfigsyncwithdatabase)
      * [`fn withInterval(interval)`](#fn-specconfigsyncwithinterval)
      * [`fn withTimeout(timeout)`](#fn-specconfigsyncwithtimeout)
    * [`obj spec.config.volumeClaimTemplate`](#obj-specconfigvolumeclaimtemplate)
      * [`fn withAccessModes(accessModes)`](#fn-specconfigvolumeclaimtemplatewithaccessmodes)
      * [`fn withAccessModesMixin(accessModes)`](#fn-specconfigvolumeclaimtemplatewithaccessmodesmixin)
      * [`fn withStorageClassName(storageClassName)`](#fn-specconfigvolumeclaimtemplatewithstorageclassname)
      * [`obj spec.config.volumeClaimTemplate.metadata`](#obj-specconfigvolumeclaimtemplatemetadata)
        * [`fn withAnnotations(annotations)`](#fn-specconfigvolumeclaimtemplatemetadatawithannotations)
        * [`fn withAnnotationsMixin(annotations)`](#fn-specconfigvolumeclaimtemplatemetadatawithannotationsmixin)
        * [`fn withLabels(labels)`](#fn-specconfigvolumeclaimtemplatemetadatawithlabels)
        * [`fn withLabelsMixin(labels)`](#fn-specconfigvolumeclaimtemplatemetadatawithlabelsmixin)
      * [`obj spec.config.volumeClaimTemplate.resources`](#obj-specconfigvolumeclaimtemplateresources)
        * [`fn withLimits(limits)`](#fn-specconfigvolumeclaimtemplateresourceswithlimits)
        * [`fn withLimitsMixin(limits)`](#fn-specconfigvolumeclaimtemplateresourceswithlimitsmixin)
        * [`fn withRequests(requests)`](#fn-specconfigvolumeclaimtemplateresourceswithrequests)
        * [`fn withRequestsMixin(requests)`](#fn-specconfigvolumeclaimtemplateresourceswithrequestsmixin)
      * [`obj spec.config.volumeClaimTemplate.selector`](#obj-specconfigvolumeclaimtemplateselector)
        * [`fn withMatchExpressions(matchExpressions)`](#fn-specconfigvolumeclaimtemplateselectorwithmatchexpressions)
        * [`fn withMatchExpressionsMixin(matchExpressions)`](#fn-specconfigvolumeclaimtemplateselectorwithmatchexpressionsmixin)
        * [`fn withMatchLabels(matchLabels)`](#fn-specconfigvolumeclaimtemplateselectorwithmatchlabels)
        * [`fn withMatchLabelsMixin(matchLabels)`](#fn-specconfigvolumeclaimtemplateselectorwithmatchlabelsmixin)
        * [`obj spec.config.volumeClaimTemplate.selector.matchExpressions`](#obj-specconfigvolumeclaimtemplateselectormatchexpressions)
          * [`fn withKey(key)`](#fn-specconfigvolumeclaimtemplateselectormatchexpressionswithkey)
          * [`fn withOperator(operator)`](#fn-specconfigvolumeclaimtemplateselectormatchexpressionswithoperator)
          * [`fn withValues(values)`](#fn-specconfigvolumeclaimtemplateselectormatchexpressionswithvalues)
          * [`fn withValuesMixin(values)`](#fn-specconfigvolumeclaimtemplateselectormatchexpressionswithvaluesmixin)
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
  * [`obj spec.guiKubernetesService`](#obj-specguikubernetesservice)
    * [`fn withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)`](#fn-specguikubernetesservicewithallocateloadbalancernodeports)
    * [`fn withExternalTrafficPolicy(externalTrafficPolicy)`](#fn-specguikubernetesservicewithexternaltrafficpolicy)
    * [`fn withLoadBalancerIP(loadBalancerIP)`](#fn-specguikubernetesservicewithloadbalancerip)
    * [`fn withLoadBalancerSourceRanges(loadBalancerSourceRanges)`](#fn-specguikubernetesservicewithloadbalancersourceranges)
    * [`fn withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)`](#fn-specguikubernetesservicewithloadbalancersourcerangesmixin)
    * [`fn withSessionAffinity(sessionAffinity)`](#fn-specguikubernetesservicewithsessionaffinity)
    * [`fn withType(type)`](#fn-specguikubernetesservicewithtype)
    * [`obj spec.guiKubernetesService.metadata`](#obj-specguikubernetesservicemetadata)
      * [`fn withAnnotations(annotations)`](#fn-specguikubernetesservicemetadatawithannotations)
      * [`fn withAnnotationsMixin(annotations)`](#fn-specguikubernetesservicemetadatawithannotationsmixin)
      * [`fn withLabels(labels)`](#fn-specguikubernetesservicemetadatawithlabels)
      * [`fn withLabelsMixin(labels)`](#fn-specguikubernetesservicemetadatawithlabelsmixin)
  * [`obj spec.imagePullSecrets`](#obj-specimagepullsecrets)
    * [`fn withName(name)`](#fn-specimagepullsecretswithname)
  * [`obj spec.inheritMetadata`](#obj-specinheritmetadata)
    * [`fn withAnnotations(annotations)`](#fn-specinheritmetadatawithannotations)
    * [`fn withAnnotationsMixin(annotations)`](#fn-specinheritmetadatawithannotationsmixin)
    * [`fn withLabels(labels)`](#fn-specinheritmetadatawithlabels)
    * [`fn withLabelsMixin(labels)`](#fn-specinheritmetadatawithlabelsmixin)
  * [`obj spec.kubernetesService`](#obj-speckubernetesservice)
    * [`fn withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)`](#fn-speckubernetesservicewithallocateloadbalancernodeports)
    * [`fn withExternalTrafficPolicy(externalTrafficPolicy)`](#fn-speckubernetesservicewithexternaltrafficpolicy)
    * [`fn withLoadBalancerIP(loadBalancerIP)`](#fn-speckubernetesservicewithloadbalancerip)
    * [`fn withLoadBalancerSourceRanges(loadBalancerSourceRanges)`](#fn-speckubernetesservicewithloadbalancersourceranges)
    * [`fn withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)`](#fn-speckubernetesservicewithloadbalancersourcerangesmixin)
    * [`fn withSessionAffinity(sessionAffinity)`](#fn-speckubernetesservicewithsessionaffinity)
    * [`fn withType(type)`](#fn-speckubernetesservicewithtype)
    * [`obj spec.kubernetesService.metadata`](#obj-speckubernetesservicemetadata)
      * [`fn withAnnotations(annotations)`](#fn-speckubernetesservicemetadatawithannotations)
      * [`fn withAnnotationsMixin(annotations)`](#fn-speckubernetesservicemetadatawithannotationsmixin)
      * [`fn withLabels(labels)`](#fn-speckubernetesservicemetadatawithlabels)
      * [`fn withLabelsMixin(labels)`](#fn-speckubernetesservicemetadatawithlabelsmixin)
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
  * [`obj spec.mariaDbRef`](#obj-specmariadbref)
    * [`fn withKind(kind)`](#fn-specmariadbrefwithkind)
    * [`fn withName(name)`](#fn-specmariadbrefwithname)
    * [`fn withNamespace(namespace)`](#fn-specmariadbrefwithnamespace)
    * [`fn withWaitForIt(waitForIt)`](#fn-specmariadbrefwithwaitforit)
  * [`obj spec.metrics`](#obj-specmetrics)
    * [`fn withEnabled(enabled)`](#fn-specmetricswithenabled)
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
    * [`obj spec.metrics.serviceMonitor`](#obj-specmetricsservicemonitor)
      * [`fn withInterval(interval)`](#fn-specmetricsservicemonitorwithinterval)
      * [`fn withJobLabel(jobLabel)`](#fn-specmetricsservicemonitorwithjoblabel)
      * [`fn withPrometheusRelease(prometheusRelease)`](#fn-specmetricsservicemonitorwithprometheusrelease)
      * [`fn withScrapeTimeout(scrapeTimeout)`](#fn-specmetricsservicemonitorwithscrapetimeout)
  * [`obj spec.monitor`](#obj-specmonitor)
    * [`fn withCooperativeMonitoring(cooperativeMonitoring)`](#fn-specmonitorwithcooperativemonitoring)
    * [`fn withInterval(interval)`](#fn-specmonitorwithinterval)
    * [`fn withModule(module)`](#fn-specmonitorwithmodule)
    * [`fn withName(name)`](#fn-specmonitorwithname)
    * [`fn withParams(params)`](#fn-specmonitorwithparams)
    * [`fn withParamsMixin(params)`](#fn-specmonitorwithparamsmixin)
    * [`fn withSuspend(suspend)`](#fn-specmonitorwithsuspend)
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
  * [`obj spec.resources`](#obj-specresources)
    * [`fn withLimits(limits)`](#fn-specresourceswithlimits)
    * [`fn withLimitsMixin(limits)`](#fn-specresourceswithlimitsmixin)
    * [`fn withRequests(requests)`](#fn-specresourceswithrequests)
    * [`fn withRequestsMixin(requests)`](#fn-specresourceswithrequestsmixin)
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
  * [`obj spec.servers`](#obj-specservers)
    * [`fn withAddress(address)`](#fn-specserverswithaddress)
    * [`fn withMaintenance(maintenance)`](#fn-specserverswithmaintenance)
    * [`fn withName(name)`](#fn-specserverswithname)
    * [`fn withParams(params)`](#fn-specserverswithparams)
    * [`fn withParamsMixin(params)`](#fn-specserverswithparamsmixin)
    * [`fn withPort(port)`](#fn-specserverswithport)
    * [`fn withProtocol(protocol)`](#fn-specserverswithprotocol)
  * [`obj spec.services`](#obj-specservices)
    * [`fn withName(name)`](#fn-specserviceswithname)
    * [`fn withParams(params)`](#fn-specserviceswithparams)
    * [`fn withParamsMixin(params)`](#fn-specserviceswithparamsmixin)
    * [`fn withRouter(router)`](#fn-specserviceswithrouter)
    * [`fn withSuspend(suspend)`](#fn-specserviceswithsuspend)
    * [`obj spec.services.listener`](#obj-specserviceslistener)
      * [`fn withName(name)`](#fn-specserviceslistenerwithname)
      * [`fn withParams(params)`](#fn-specserviceslistenerwithparams)
      * [`fn withParamsMixin(params)`](#fn-specserviceslistenerwithparamsmixin)
      * [`fn withPort(port)`](#fn-specserviceslistenerwithport)
      * [`fn withProtocol(protocol)`](#fn-specserviceslistenerwithprotocol)
      * [`fn withSuspend(suspend)`](#fn-specserviceslistenerwithsuspend)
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
  * [`obj spec.tls`](#obj-spectls)
    * [`fn withEnabled(enabled)`](#fn-spectlswithenabled)
    * [`fn withReplicationSSLEnabled(replicationSSLEnabled)`](#fn-spectlswithreplicationsslenabled)
    * [`fn withVerifyPeerCertificate(verifyPeerCertificate)`](#fn-spectlswithverifypeercertificate)
    * [`fn withVerifyPeerHost(verifyPeerHost)`](#fn-spectlswithverifypeerhost)
    * [`obj spec.tls.adminCASecretRef`](#obj-spectlsadmincasecretref)
      * [`fn withName(name)`](#fn-spectlsadmincasecretrefwithname)
    * [`obj spec.tls.adminCertIssuerRef`](#obj-spectlsadmincertissuerref)
      * [`fn withGroup(group)`](#fn-spectlsadmincertissuerrefwithgroup)
      * [`fn withKind(kind)`](#fn-spectlsadmincertissuerrefwithkind)
      * [`fn withName(name)`](#fn-spectlsadmincertissuerrefwithname)
    * [`obj spec.tls.adminCertSecretRef`](#obj-spectlsadmincertsecretref)
      * [`fn withName(name)`](#fn-spectlsadmincertsecretrefwithname)
    * [`obj spec.tls.listenerCASecretRef`](#obj-spectlslistenercasecretref)
      * [`fn withName(name)`](#fn-spectlslistenercasecretrefwithname)
    * [`obj spec.tls.listenerCertIssuerRef`](#obj-spectlslistenercertissuerref)
      * [`fn withGroup(group)`](#fn-spectlslistenercertissuerrefwithgroup)
      * [`fn withKind(kind)`](#fn-spectlslistenercertissuerrefwithkind)
      * [`fn withName(name)`](#fn-spectlslistenercertissuerrefwithname)
    * [`obj spec.tls.listenerCertSecretRef`](#obj-spectlslistenercertsecretref)
      * [`fn withName(name)`](#fn-spectlslistenercertsecretrefwithname)
    * [`obj spec.tls.serverCASecretRef`](#obj-spectlsservercasecretref)
      * [`fn withName(name)`](#fn-spectlsservercasecretrefwithname)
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
    * [`fn withType(type)`](#fn-specupdatestrategywithtype)
    * [`obj spec.updateStrategy.rollingUpdate`](#obj-specupdatestrategyrollingupdate)
      * [`fn withMaxUnavailable(maxUnavailable)`](#fn-specupdatestrategyrollingupdatewithmaxunavailable)
      * [`fn withPartition(partition)`](#fn-specupdatestrategyrollingupdatewithpartition)
  * [`obj spec.volumeMounts`](#obj-specvolumemounts)
    * [`fn withMountPath(mountPath)`](#fn-specvolumemountswithmountpath)
    * [`fn withName(name)`](#fn-specvolumemountswithname)
    * [`fn withReadOnly(readOnly)`](#fn-specvolumemountswithreadonly)
    * [`fn withSubPath(subPath)`](#fn-specvolumemountswithsubpath)

## Fields

### fn new

```ts
new(name)
```

new returns an instance of MaxScale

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

"MaxScaleSpec defines the desired state of MaxScale."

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

"Image name to be used by the MaxScale instances. The supported format is `<image>:<tag>`.\nOnly MaxScale official images are supported."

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

### fn spec.withPrimaryServer

```ts
withPrimaryServer(primaryServer)
```

"PrimaryServer specifies the desired primary server. Setting this field triggers a switchover operation in MaxScale to the desired server.\nThis option is only valid when using monitors that support switchover, currently limited to the MariaDB monitor."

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

### fn spec.withRequeueInterval

```ts
withRequeueInterval(requeueInterval)
```

"RequeueInterval is used to perform requeue reconciliations. If not defined, it defaults to 10s."

### fn spec.withServers

```ts
withServers(servers)
```

"Servers are the MariaDB servers to forward traffic to. It is required if 'spec.mariaDbRef' is not provided."

### fn spec.withServersMixin

```ts
withServersMixin(servers)
```

"Servers are the MariaDB servers to forward traffic to. It is required if 'spec.mariaDbRef' is not provided."

**Note:** This function appends passed data to existing values

### fn spec.withServiceAccountName

```ts
withServiceAccountName(serviceAccountName)
```

"ServiceAccountName is the name of the ServiceAccount to be used by the Pods."

### fn spec.withServices

```ts
withServices(services)
```

"Services define how the traffic is forwarded to the MariaDB servers. It is defaulted if not provided."

### fn spec.withServicesMixin

```ts
withServicesMixin(services)
```

"Services define how the traffic is forwarded to the MariaDB servers. It is defaulted if not provided."

**Note:** This function appends passed data to existing values

### fn spec.withSuspend

```ts
withSuspend(suspend)
```

"Suspend indicates whether the current resource should be suspended or not.\nThis can be useful for maintenance, as disabling the reconciliation prevents the operator from interfering with user operations during maintenance activities."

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

## obj spec.admin

"Admin configures the admin REST API and GUI."

### fn spec.admin.withGuiEnabled

```ts
withGuiEnabled(guiEnabled)
```

"GuiEnabled indicates whether the admin GUI should be enabled."

### fn spec.admin.withPort

```ts
withPort(port)
```

"Port where the admin REST API and GUI will be exposed."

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

## obj spec.auth

"Auth defines the credentials required for MaxScale to connect to MariaDB."

### fn spec.auth.withAdminUsername

```ts
withAdminUsername(adminUsername)
```

"AdminUsername is an admin username to call the admin REST API. It is defaulted if not provided."

### fn spec.auth.withClientMaxConnections

```ts
withClientMaxConnections(clientMaxConnections)
```

"ClientMaxConnections defines the maximum number of connections that the client can establish.\nIf HA is enabled, make sure to increase this value, as more MaxScale replicas implies more connections.\nIt defaults to 30 times the number of MaxScale replicas."

### fn spec.auth.withClientUsername

```ts
withClientUsername(clientUsername)
```

"ClientUsername is the user to connect to MaxScale. It is defaulted if not provided."

### fn spec.auth.withDeleteDefaultAdmin

```ts
withDeleteDefaultAdmin(deleteDefaultAdmin)
```

"DeleteDefaultAdmin determines whether the default admin user should be deleted after the initial configuration. If not provided, it defaults to true."

### fn spec.auth.withGenerate

```ts
withGenerate(generate)
```

"Generate  defies whether the operator should generate users and grants for MaxScale to work.\nIt only supports MariaDBs specified via spec.mariaDbRef."

### fn spec.auth.withMetricsUsername

```ts
withMetricsUsername(metricsUsername)
```

"MetricsUsername is an metrics username to call the REST API. It is defaulted if metrics are enabled."

### fn spec.auth.withMonitorMaxConnections

```ts
withMonitorMaxConnections(monitorMaxConnections)
```

"MonitorMaxConnections defines the maximum number of connections that the monitor can establish.\nIf HA is enabled, make sure to increase this value, as more MaxScale replicas implies more connections.\nIt defaults to 30 times the number of MaxScale replicas."

### fn spec.auth.withMonitorUsername

```ts
withMonitorUsername(monitorUsername)
```

"MonitorUsername is the user used by MaxScale monitor to connect to MariaDB server. It is defaulted if not provided."

### fn spec.auth.withServerMaxConnections

```ts
withServerMaxConnections(serverMaxConnections)
```

"ServerMaxConnections defines the maximum number of connections that the server can establish.\nIf HA is enabled, make sure to increase this value, as more MaxScale replicas implies more connections.\nIt defaults to 30 times the number of MaxScale replicas."

### fn spec.auth.withServerUsername

```ts
withServerUsername(serverUsername)
```

"ServerUsername is the user used by MaxScale to connect to MariaDB server. It is defaulted if not provided."

### fn spec.auth.withSyncMaxConnections

```ts
withSyncMaxConnections(syncMaxConnections)
```

"SyncMaxConnections defines the maximum number of connections that the sync can establish.\nIf HA is enabled, make sure to increase this value, as more MaxScale replicas implies more connections.\nIt defaults to 30 times the number of MaxScale replicas."

### fn spec.auth.withSyncUsername

```ts
withSyncUsername(syncUsername)
```

"MonitoSyncUsernamerUsername is the user used by MaxScale config sync to connect to MariaDB server. It is defaulted when HA is enabled."

## obj spec.auth.adminPasswordSecretKeyRef

"AdminPasswordSecretKeyRef is Secret key reference to the admin password to call the admin REST API. It is defaulted if not provided."

### fn spec.auth.adminPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.auth.adminPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.auth.adminPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.auth.clientPasswordSecretKeyRef

"ClientPasswordSecretKeyRef is Secret key reference to the password to connect to MaxScale. It is defaulted if not provided.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.auth.clientPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.auth.clientPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.auth.clientPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.auth.metricsPasswordSecretKeyRef

"MetricsPasswordSecretKeyRef is Secret key reference to the metrics password to call the admib REST API. It is defaulted if metrics are enabled."

### fn spec.auth.metricsPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.auth.metricsPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.auth.metricsPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.auth.monitorPasswordSecretKeyRef

"MonitorPasswordSecretKeyRef is Secret key reference to the password used by MaxScale monitor to connect to MariaDB server. It is defaulted if not provided.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.auth.monitorPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.auth.monitorPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.auth.monitorPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.auth.serverPasswordSecretKeyRef

"ServerPasswordSecretKeyRef is Secret key reference to the password used by MaxScale to connect to MariaDB server. It is defaulted if not provided.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.auth.serverPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.auth.serverPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.auth.serverPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.auth.syncPasswordSecretKeyRef

"SyncPasswordSecretKeyRef is Secret key reference to the password used by MaxScale config to connect to MariaDB server. It is defaulted when HA is enabled.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.auth.syncPasswordSecretKeyRef.withGenerate

```ts
withGenerate(generate)
```

"Generate indicates whether the Secret should be generated if the Secret referenced is not present."

### fn spec.auth.syncPasswordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.auth.syncPasswordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.config

"Config defines the MaxScale configuration."

### fn spec.config.withParams

```ts
withParams(params)
```

"Params is a key value pair of parameters to be used in the MaxScale static configuration file.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#global-settings."

### fn spec.config.withParamsMixin

```ts
withParamsMixin(params)
```

"Params is a key value pair of parameters to be used in the MaxScale static configuration file.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#global-settings."

**Note:** This function appends passed data to existing values

## obj spec.config.sync

"Sync defines how to replicate configuration across MaxScale replicas. It is defaulted when HA is enabled."

### fn spec.config.sync.withDatabase

```ts
withDatabase(database)
```

"Database is the MariaDB logical database where the 'maxscale_config' table will be created in order to persist and synchronize config changes. If not provided, it defaults to 'mysql'."

### fn spec.config.sync.withInterval

```ts
withInterval(interval)
```

"Interval defines the config synchronization interval. It is defaulted if not provided."

### fn spec.config.sync.withTimeout

```ts
withTimeout(timeout)
```

"Interval defines the config synchronization timeout. It is defaulted if not provided."

## obj spec.config.volumeClaimTemplate

"VolumeClaimTemplate provides a template to define the PVCs for storing MaxScale runtime configuration files. It is defaulted if not provided."

### fn spec.config.volumeClaimTemplate.withAccessModes

```ts
withAccessModes(accessModes)
```



### fn spec.config.volumeClaimTemplate.withAccessModesMixin

```ts
withAccessModesMixin(accessModes)
```



**Note:** This function appends passed data to existing values

### fn spec.config.volumeClaimTemplate.withStorageClassName

```ts
withStorageClassName(storageClassName)
```



## obj spec.config.volumeClaimTemplate.metadata

"Metadata to be added to the PVC metadata."

### fn spec.config.volumeClaimTemplate.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.config.volumeClaimTemplate.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.config.volumeClaimTemplate.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.config.volumeClaimTemplate.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.config.volumeClaimTemplate.resources

"VolumeResourceRequirements describes the storage resource requirements for a volume."

### fn spec.config.volumeClaimTemplate.resources.withLimits

```ts
withLimits(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.config.volumeClaimTemplate.resources.withLimitsMixin

```ts
withLimitsMixin(limits)
```

"Limits describes the maximum amount of compute resources allowed.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

### fn spec.config.volumeClaimTemplate.resources.withRequests

```ts
withRequests(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

### fn spec.config.volumeClaimTemplate.resources.withRequestsMixin

```ts
withRequestsMixin(requests)
```

"Requests describes the minimum amount of compute resources required.\nIf Requests is omitted for a container, it defaults to Limits if that is explicitly specified,\notherwise to an implementation-defined value. Requests cannot exceed Limits.\nMore info: https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"

**Note:** This function appends passed data to existing values

## obj spec.config.volumeClaimTemplate.selector

"A label selector is a label query over a set of resources. The result of matchLabels and\nmatchExpressions are ANDed. An empty label selector matches all objects. A null\nlabel selector matches no objects."

### fn spec.config.volumeClaimTemplate.selector.withMatchExpressions

```ts
withMatchExpressions(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.config.volumeClaimTemplate.selector.withMatchExpressionsMixin

```ts
withMatchExpressionsMixin(matchExpressions)
```

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

**Note:** This function appends passed data to existing values

### fn spec.config.volumeClaimTemplate.selector.withMatchLabels

```ts
withMatchLabels(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

### fn spec.config.volumeClaimTemplate.selector.withMatchLabelsMixin

```ts
withMatchLabelsMixin(matchLabels)
```

"matchLabels is a map of {key,value} pairs. A single {key,value} in the matchLabels\nmap is equivalent to an element of matchExpressions, whose key field is \"key\", the\noperator is \"In\", and the values array contains only \"value\". The requirements are ANDed."

**Note:** This function appends passed data to existing values

## obj spec.config.volumeClaimTemplate.selector.matchExpressions

"matchExpressions is a list of label selector requirements. The requirements are ANDed."

### fn spec.config.volumeClaimTemplate.selector.matchExpressions.withKey

```ts
withKey(key)
```

"key is the label key that the selector applies to."

### fn spec.config.volumeClaimTemplate.selector.matchExpressions.withOperator

```ts
withOperator(operator)
```

"operator represents a key's relationship to a set of values.\nValid operators are In, NotIn, Exists and DoesNotExist."

### fn spec.config.volumeClaimTemplate.selector.matchExpressions.withValues

```ts
withValues(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

### fn spec.config.volumeClaimTemplate.selector.matchExpressions.withValuesMixin

```ts
withValuesMixin(values)
```

"values is an array of string values. If the operator is In or NotIn,\nthe values array must be non-empty. If the operator is Exists or DoesNotExist,\nthe values array must be empty. This array is replaced during a strategic\nmerge patch."

**Note:** This function appends passed data to existing values

## obj spec.connection

"Connection provides a template to define the Connection for MaxScale."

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



## obj spec.guiKubernetesService

"GuiKubernetesService defines a template for a Kubernetes Service object to connect to MaxScale's GUI."

### fn spec.guiKubernetesService.withAllocateLoadBalancerNodePorts

```ts
withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)
```

"AllocateLoadBalancerNodePorts Service field."

### fn spec.guiKubernetesService.withExternalTrafficPolicy

```ts
withExternalTrafficPolicy(externalTrafficPolicy)
```

"ExternalTrafficPolicy Service field."

### fn spec.guiKubernetesService.withLoadBalancerIP

```ts
withLoadBalancerIP(loadBalancerIP)
```

"LoadBalancerIP Service field."

### fn spec.guiKubernetesService.withLoadBalancerSourceRanges

```ts
withLoadBalancerSourceRanges(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

### fn spec.guiKubernetesService.withLoadBalancerSourceRangesMixin

```ts
withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

**Note:** This function appends passed data to existing values

### fn spec.guiKubernetesService.withSessionAffinity

```ts
withSessionAffinity(sessionAffinity)
```

"SessionAffinity Service field."

### fn spec.guiKubernetesService.withType

```ts
withType(type)
```

"Type is the Service type. One of `ClusterIP`, `NodePort` or `LoadBalancer`. If not defined, it defaults to `ClusterIP`."

## obj spec.guiKubernetesService.metadata

"Metadata to be added to the Service metadata."

### fn spec.guiKubernetesService.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.guiKubernetesService.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.guiKubernetesService.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.guiKubernetesService.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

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

## obj spec.kubernetesService

"KubernetesService defines a template for a Kubernetes Service object to connect to MaxScale."

### fn spec.kubernetesService.withAllocateLoadBalancerNodePorts

```ts
withAllocateLoadBalancerNodePorts(allocateLoadBalancerNodePorts)
```

"AllocateLoadBalancerNodePorts Service field."

### fn spec.kubernetesService.withExternalTrafficPolicy

```ts
withExternalTrafficPolicy(externalTrafficPolicy)
```

"ExternalTrafficPolicy Service field."

### fn spec.kubernetesService.withLoadBalancerIP

```ts
withLoadBalancerIP(loadBalancerIP)
```

"LoadBalancerIP Service field."

### fn spec.kubernetesService.withLoadBalancerSourceRanges

```ts
withLoadBalancerSourceRanges(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

### fn spec.kubernetesService.withLoadBalancerSourceRangesMixin

```ts
withLoadBalancerSourceRangesMixin(loadBalancerSourceRanges)
```

"LoadBalancerSourceRanges Service field."

**Note:** This function appends passed data to existing values

### fn spec.kubernetesService.withSessionAffinity

```ts
withSessionAffinity(sessionAffinity)
```

"SessionAffinity Service field."

### fn spec.kubernetesService.withType

```ts
withType(type)
```

"Type is the Service type. One of `ClusterIP`, `NodePort` or `LoadBalancer`. If not defined, it defaults to `ClusterIP`."

## obj spec.kubernetesService.metadata

"Metadata to be added to the Service metadata."

### fn spec.kubernetesService.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.kubernetesService.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.kubernetesService.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.kubernetesService.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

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



## obj spec.mariaDbRef

"MariaDBRef is a reference to the MariaDB that MaxScale points to. It is used to initialize the servers field."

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

## obj spec.metrics

"Metrics configures metrics and how to scrape them."

### fn spec.metrics.withEnabled

```ts
withEnabled(enabled)
```

"Enabled is a flag to enable Metrics"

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

## obj spec.monitor

"Monitor monitors MariaDB server instances. It is required if 'spec.mariaDbRef' is not provided."

### fn spec.monitor.withCooperativeMonitoring

```ts
withCooperativeMonitoring(cooperativeMonitoring)
```

"CooperativeMonitoring enables coordination between multiple MaxScale instances running monitors. It is defaulted when HA is enabled."

### fn spec.monitor.withInterval

```ts
withInterval(interval)
```

"Interval used to monitor MariaDB servers. It is defaulted if not provided."

### fn spec.monitor.withModule

```ts
withModule(module)
```

"Module is the module to use to monitor MariaDB servers. It is mandatory when no MariaDB reference is provided."

### fn spec.monitor.withName

```ts
withName(name)
```

"Name is the identifier of the monitor. It is defaulted if not provided."

### fn spec.monitor.withParams

```ts
withParams(params)
```

"Params defines extra parameters to pass to the monitor.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-common-monitor-parameters/.\nMonitor specific parameter are also supported:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-galera-monitor/#galera-monitor-optional-parameters.\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-monitor/#configuration."

### fn spec.monitor.withParamsMixin

```ts
withParamsMixin(params)
```

"Params defines extra parameters to pass to the monitor.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-common-monitor-parameters/.\nMonitor specific parameter are also supported:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-galera-monitor/#galera-monitor-optional-parameters.\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-monitor/#configuration."

**Note:** This function appends passed data to existing values

### fn spec.monitor.withSuspend

```ts
withSuspend(suspend)
```

"Suspend indicates whether the current resource should be suspended or not.\nThis can be useful for maintenance, as disabling the reconciliation prevents the operator from interfering with user operations during maintenance activities."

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

## obj spec.servers

"Servers are the MariaDB servers to forward traffic to. It is required if 'spec.mariaDbRef' is not provided."

### fn spec.servers.withAddress

```ts
withAddress(address)
```

"Address is the network address of the MariaDB server."

### fn spec.servers.withMaintenance

```ts
withMaintenance(maintenance)
```

"Maintenance indicates whether the server is in maintenance mode."

### fn spec.servers.withName

```ts
withName(name)
```

"Name is the identifier of the MariaDB server."

### fn spec.servers.withParams

```ts
withParams(params)
```

"Params defines extra parameters to pass to the server.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#server_1."

### fn spec.servers.withParamsMixin

```ts
withParamsMixin(params)
```

"Params defines extra parameters to pass to the server.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#server_1."

**Note:** This function appends passed data to existing values

### fn spec.servers.withPort

```ts
withPort(port)
```

"Port is the network port of the MariaDB server. If not provided, it defaults to 3306."

### fn spec.servers.withProtocol

```ts
withProtocol(protocol)
```

"Protocol is the MaxScale protocol to use when communicating with this MariaDB server. If not provided, it defaults to MariaDBBackend."

## obj spec.services

"Services define how the traffic is forwarded to the MariaDB servers. It is defaulted if not provided."

### fn spec.services.withName

```ts
withName(name)
```

"Name is the identifier of the MaxScale service."

### fn spec.services.withParams

```ts
withParams(params)
```

"Params defines extra parameters to pass to the service.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#service_1.\nRouter specific parameter are also supported:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-readwritesplit/#configuration.\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-readconnroute/#configuration."

### fn spec.services.withParamsMixin

```ts
withParamsMixin(params)
```

"Params defines extra parameters to pass to the service.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#service_1.\nRouter specific parameter are also supported:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-readwritesplit/#configuration.\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-readconnroute/#configuration."

**Note:** This function appends passed data to existing values

### fn spec.services.withRouter

```ts
withRouter(router)
```

"Router is the type of router to use."

### fn spec.services.withSuspend

```ts
withSuspend(suspend)
```

"Suspend indicates whether the current resource should be suspended or not.\nThis can be useful for maintenance, as disabling the reconciliation prevents the operator from interfering with user operations during maintenance activities."

## obj spec.services.listener

"MaxScaleListener defines how the MaxScale server will listen for connections."

### fn spec.services.listener.withName

```ts
withName(name)
```

"Name is the identifier of the listener. It is defaulted if not provided"

### fn spec.services.listener.withParams

```ts
withParams(params)
```

"Params defines extra parameters to pass to the listener.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#listener_1."

### fn spec.services.listener.withParamsMixin

```ts
withParamsMixin(params)
```

"Params defines extra parameters to pass to the listener.\nAny parameter supported by MaxScale may be specified here. See reference:\nhttps://mariadb.com/kb/en/mariadb-maxscale-2308-mariadb-maxscale-configuration-guide/#listener_1."

**Note:** This function appends passed data to existing values

### fn spec.services.listener.withPort

```ts
withPort(port)
```

"Port is the network port where the MaxScale server will listen."

### fn spec.services.listener.withProtocol

```ts
withProtocol(protocol)
```

"Protocol is the MaxScale protocol to use when communicating with the client. If not provided, it defaults to MariaDBProtocol."

### fn spec.services.listener.withSuspend

```ts
withSuspend(suspend)
```

"Suspend indicates whether the current resource should be suspended or not.\nThis can be useful for maintenance, as disabling the reconciliation prevents the operator from interfering with user operations during maintenance activities."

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



## obj spec.tls

"TLS defines the PKI to be used with MaxScale."

### fn spec.tls.withEnabled

```ts
withEnabled(enabled)
```

"Enabled indicates whether TLS is enabled, determining if certificates should be issued and mounted to the MaxScale instance.\nIt is enabled by default when the referred MariaDB instance (via mariaDbRef) has TLS enabled and enforced."

### fn spec.tls.withReplicationSSLEnabled

```ts
withReplicationSSLEnabled(replicationSSLEnabled)
```

"ReplicationSSLEnabled specifies whether the replication SSL is enabled. If enabled, the SSL options will be added to the server configuration.\nIt is enabled by default when the referred MariaDB instance (via mariaDbRef) has replication enabled.\nIf the MariaDB servers are manually provided by the user via the 'servers' field, this must be set by the user as well."

### fn spec.tls.withVerifyPeerCertificate

```ts
withVerifyPeerCertificate(verifyPeerCertificate)
```

"VerifyPeerCertificate specifies whether the peer certificate's signature should be validated against the CA.\nIt is disabled by default."

### fn spec.tls.withVerifyPeerHost

```ts
withVerifyPeerHost(verifyPeerHost)
```

"VerifyPeerHost specifies whether the peer certificate's SANs should match the peer host.\nIt is disabled by default."

## obj spec.tls.adminCASecretRef

"AdminCASecretRef is a reference to a Secret containing the admin certificate authority keypair. It is used to establish trust and issue certificates for the MaxScale's administrative REST API and GUI.\nOne of:\n- Secret containing both the 'ca.crt' and 'ca.key' keys. This allows you to bring your own CA to Kubernetes to issue certificates.\n- Secret containing only the 'ca.crt' in order to establish trust. In this case, either adminCertSecretRef or adminCertIssuerRef fields must be provided.\nIf not provided, a self-signed CA will be provisioned to issue the server certificate."

### fn spec.tls.adminCASecretRef.withName

```ts
withName(name)
```



## obj spec.tls.adminCertIssuerRef

"AdminCertIssuerRef is a reference to a cert-manager issuer object used to issue the MaxScale's administrative REST API and GUI certificate. cert-manager must be installed previously in the cluster.\nIt is mutually exclusive with adminCertSecretRef.\nBy default, the Secret field 'ca.crt' provisioned by cert-manager will be added to the trust chain. A custom trust bundle may be specified via adminCASecretRef."

### fn spec.tls.adminCertIssuerRef.withGroup

```ts
withGroup(group)
```

"Group of the resource being referred to."

### fn spec.tls.adminCertIssuerRef.withKind

```ts
withKind(kind)
```

"Kind of the resource being referred to."

### fn spec.tls.adminCertIssuerRef.withName

```ts
withName(name)
```

"Name of the resource being referred to."

## obj spec.tls.adminCertSecretRef

"AdminCertSecretRef is a reference to a TLS Secret used by the MaxScale's administrative REST API and GUI."

### fn spec.tls.adminCertSecretRef.withName

```ts
withName(name)
```



## obj spec.tls.listenerCASecretRef

"ListenerCASecretRef is a reference to a Secret containing the listener certificate authority keypair. It is used to establish trust and issue certificates for the MaxScale's listeners.\nOne of:\n- Secret containing both the 'ca.crt' and 'ca.key' keys. This allows you to bring your own CA to Kubernetes to issue certificates.\n- Secret containing only the 'ca.crt' in order to establish trust. In this case, either listenerCertSecretRef or listenerCertIssuerRef fields must be provided.\nIf not provided, a self-signed CA will be provisioned to issue the listener certificate."

### fn spec.tls.listenerCASecretRef.withName

```ts
withName(name)
```



## obj spec.tls.listenerCertIssuerRef

"ListenerCertIssuerRef is a reference to a cert-manager issuer object used to issue the MaxScale's listeners certificate. cert-manager must be installed previously in the cluster.\nIt is mutually exclusive with listenerCertSecretRef.\nBy default, the Secret field 'ca.crt' provisioned by cert-manager will be added to the trust chain. A custom trust bundle may be specified via listenerCASecretRef."

### fn spec.tls.listenerCertIssuerRef.withGroup

```ts
withGroup(group)
```

"Group of the resource being referred to."

### fn spec.tls.listenerCertIssuerRef.withKind

```ts
withKind(kind)
```

"Kind of the resource being referred to."

### fn spec.tls.listenerCertIssuerRef.withName

```ts
withName(name)
```

"Name of the resource being referred to."

## obj spec.tls.listenerCertSecretRef

"ListenerCertSecretRef is a reference to a TLS Secret used by the MaxScale's listeners."

### fn spec.tls.listenerCertSecretRef.withName

```ts
withName(name)
```



## obj spec.tls.serverCASecretRef

"ServerCASecretRef is a reference to a Secret containing the MariaDB server CA certificates. It is used to establish trust with MariaDB servers.\nThe Secret should contain a 'ca.crt' key in order to establish trust.\nIf not provided, and the reference to a MariaDB resource is set (mariaDbRef), it will be defaulted to the referred MariaDB CA bundle."

### fn spec.tls.serverCASecretRef.withName

```ts
withName(name)
```



## obj spec.tls.serverCertSecretRef

"ServerCertSecretRef is a reference to a TLS Secret used by MaxScale to connect to the MariaDB servers.\nIf not provided, and the reference to a MariaDB resource is set (mariaDbRef), it will be defaulted to the referred MariaDB client certificate (clientCertSecretRef)."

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

"UpdateStrategy defines the update strategy for the StatefulSet object."

### fn spec.updateStrategy.withType

```ts
withType(type)
```

"Type indicates the type of the StatefulSetUpdateStrategy.\nDefault is RollingUpdate."

## obj spec.updateStrategy.rollingUpdate

"RollingUpdate is used to communicate parameters when Type is RollingUpdateStatefulSetStrategyType."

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

