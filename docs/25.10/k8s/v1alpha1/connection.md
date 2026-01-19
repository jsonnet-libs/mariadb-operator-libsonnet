---
permalink: /25.10/k8s/v1alpha1/connection/
---

# k8s.v1alpha1.connection

"Connection is the Schema for the connections API. It is used to configure connection strings for the applications connecting to MariaDB."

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
  * [`fn withDatabase(database)`](#fn-specwithdatabase)
  * [`fn withHost(host)`](#fn-specwithhost)
  * [`fn withParams(params)`](#fn-specwithparams)
  * [`fn withParamsMixin(params)`](#fn-specwithparamsmixin)
  * [`fn withPort(port)`](#fn-specwithport)
  * [`fn withSecretName(secretName)`](#fn-specwithsecretname)
  * [`fn withServiceName(serviceName)`](#fn-specwithservicename)
  * [`fn withUsername(username)`](#fn-specwithusername)
  * [`obj spec.healthCheck`](#obj-spechealthcheck)
    * [`fn withInterval(interval)`](#fn-spechealthcheckwithinterval)
    * [`fn withRetryInterval(retryInterval)`](#fn-spechealthcheckwithretryinterval)
  * [`obj spec.mariaDbRef`](#obj-specmariadbref)
    * [`fn withKind(kind)`](#fn-specmariadbrefwithkind)
    * [`fn withName(name)`](#fn-specmariadbrefwithname)
    * [`fn withNamespace(namespace)`](#fn-specmariadbrefwithnamespace)
    * [`fn withWaitForIt(waitForIt)`](#fn-specmariadbrefwithwaitforit)
  * [`obj spec.maxScaleRef`](#obj-specmaxscaleref)
    * [`fn withName(name)`](#fn-specmaxscalerefwithname)
    * [`fn withNamespace(namespace)`](#fn-specmaxscalerefwithnamespace)
  * [`obj spec.passwordSecretKeyRef`](#obj-specpasswordsecretkeyref)
    * [`fn withKey(key)`](#fn-specpasswordsecretkeyrefwithkey)
    * [`fn withName(name)`](#fn-specpasswordsecretkeyrefwithname)
  * [`obj spec.secretTemplate`](#obj-specsecrettemplate)
    * [`fn withDatabaseKey(databaseKey)`](#fn-specsecrettemplatewithdatabasekey)
    * [`fn withFormat(format)`](#fn-specsecrettemplatewithformat)
    * [`fn withHostKey(hostKey)`](#fn-specsecrettemplatewithhostkey)
    * [`fn withKey(key)`](#fn-specsecrettemplatewithkey)
    * [`fn withPasswordKey(passwordKey)`](#fn-specsecrettemplatewithpasswordkey)
    * [`fn withPortKey(portKey)`](#fn-specsecrettemplatewithportkey)
    * [`fn withUsernameKey(usernameKey)`](#fn-specsecrettemplatewithusernamekey)
    * [`obj spec.secretTemplate.metadata`](#obj-specsecrettemplatemetadata)
      * [`fn withAnnotations(annotations)`](#fn-specsecrettemplatemetadatawithannotations)
      * [`fn withAnnotationsMixin(annotations)`](#fn-specsecrettemplatemetadatawithannotationsmixin)
      * [`fn withLabels(labels)`](#fn-specsecrettemplatemetadatawithlabels)
      * [`fn withLabelsMixin(labels)`](#fn-specsecrettemplatemetadatawithlabelsmixin)
  * [`obj spec.tlsClientCertSecretRef`](#obj-spectlsclientcertsecretref)
    * [`fn withName(name)`](#fn-spectlsclientcertsecretrefwithname)

## Fields

### fn new

```ts
new(name)
```

new returns an instance of Connection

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

"ConnectionSpec defines the desired state of Connection"

### fn spec.withDatabase

```ts
withDatabase(database)
```

"Database to use when configuring the Connection."

### fn spec.withHost

```ts
withHost(host)
```

"Host to connect to. If not provided, it defaults to the MariaDB host or to the MaxScale host."

### fn spec.withParams

```ts
withParams(params)
```

"Params to be used in the Connection."

### fn spec.withParamsMixin

```ts
withParamsMixin(params)
```

"Params to be used in the Connection."

**Note:** This function appends passed data to existing values

### fn spec.withPort

```ts
withPort(port)
```

"Port to connect to. If not provided, it defaults to the MariaDB port or to the first MaxScale listener."

### fn spec.withSecretName

```ts
withSecretName(secretName)
```

"SecretName to be used in the Connection."

### fn spec.withServiceName

```ts
withServiceName(serviceName)
```

"ServiceName to be used in the Connection."

### fn spec.withUsername

```ts
withUsername(username)
```

"Username to use for configuring the Connection."

## obj spec.healthCheck

"HealthCheck to be used in the Connection."

### fn spec.healthCheck.withInterval

```ts
withInterval(interval)
```

"Interval used to perform health checks."

### fn spec.healthCheck.withRetryInterval

```ts
withRetryInterval(retryInterval)
```

"RetryInterval is the interval used to perform health check retries."

## obj spec.mariaDbRef

"MariaDBRef is a reference to the MariaDB to connect to. Either MariaDBRef or MaxScaleRef must be provided."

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

## obj spec.maxScaleRef

"MaxScaleRef is a reference to the MaxScale to connect to. Either MariaDBRef or MaxScaleRef must be provided."

### fn spec.maxScaleRef.withName

```ts
withName(name)
```



### fn spec.maxScaleRef.withNamespace

```ts
withNamespace(namespace)
```



## obj spec.passwordSecretKeyRef

"PasswordSecretKeyRef is a reference to the password to use for configuring the Connection.\nEither passwordSecretKeyRef or tlsClientCertSecretRef must be provided as client credentials.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the password."

### fn spec.passwordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.passwordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.secretTemplate

"SecretTemplate to be used in the Connection."

### fn spec.secretTemplate.withDatabaseKey

```ts
withDatabaseKey(databaseKey)
```

"DatabaseKey to be used in the Secret."

### fn spec.secretTemplate.withFormat

```ts
withFormat(format)
```

"Format to be used in the Secret."

### fn spec.secretTemplate.withHostKey

```ts
withHostKey(hostKey)
```

"HostKey to be used in the Secret."

### fn spec.secretTemplate.withKey

```ts
withKey(key)
```

"Key to be used in the Secret."

### fn spec.secretTemplate.withPasswordKey

```ts
withPasswordKey(passwordKey)
```

"PasswordKey to be used in the Secret."

### fn spec.secretTemplate.withPortKey

```ts
withPortKey(portKey)
```

"PortKey to be used in the Secret."

### fn spec.secretTemplate.withUsernameKey

```ts
withUsernameKey(usernameKey)
```

"UsernameKey to be used in the Secret."

## obj spec.secretTemplate.metadata

"Metadata to be added to the Secret object."

### fn spec.secretTemplate.metadata.withAnnotations

```ts
withAnnotations(annotations)
```

"Annotations to be added to children resources."

### fn spec.secretTemplate.metadata.withAnnotationsMixin

```ts
withAnnotationsMixin(annotations)
```

"Annotations to be added to children resources."

**Note:** This function appends passed data to existing values

### fn spec.secretTemplate.metadata.withLabels

```ts
withLabels(labels)
```

"Labels to be added to children resources."

### fn spec.secretTemplate.metadata.withLabelsMixin

```ts
withLabelsMixin(labels)
```

"Labels to be added to children resources."

**Note:** This function appends passed data to existing values

## obj spec.tlsClientCertSecretRef

"TLSClientCertSecretRef is a reference to a Kubernetes TLS Secret used as authentication when checking the connection health.\nEither passwordSecretKeyRef or tlsClientCertSecretRef must be provided as client credentials.\nIf not provided, the client certificate provided by the referred MariaDB is used if TLS is enabled.\nIf the referred Secret is labeled with \"k8s.mariadb.com/watch\", updates may be performed to the Secret in order to update the client certificate."

### fn spec.tlsClientCertSecretRef.withName

```ts
withName(name)
```

