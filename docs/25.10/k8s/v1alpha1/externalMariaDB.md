---
permalink: /25.10/k8s/v1alpha1/externalMariaDB/
---

# k8s.v1alpha1.externalMariaDB

"ExternalMariaDB is the Schema for the external MariaDBs API. It is used to define external MariaDB server."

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
  * [`fn withHost(host)`](#fn-specwithhost)
  * [`fn withImage(image)`](#fn-specwithimage)
  * [`fn withImagePullPolicy(imagePullPolicy)`](#fn-specwithimagepullpolicy)
  * [`fn withImagePullSecrets(imagePullSecrets)`](#fn-specwithimagepullsecrets)
  * [`fn withImagePullSecretsMixin(imagePullSecrets)`](#fn-specwithimagepullsecretsmixin)
  * [`fn withPort(port)`](#fn-specwithport)
  * [`fn withUsername(username)`](#fn-specwithusername)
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
  * [`obj spec.imagePullSecrets`](#obj-specimagepullsecrets)
    * [`fn withName(name)`](#fn-specimagepullsecretswithname)
  * [`obj spec.inheritMetadata`](#obj-specinheritmetadata)
    * [`fn withAnnotations(annotations)`](#fn-specinheritmetadatawithannotations)
    * [`fn withAnnotationsMixin(annotations)`](#fn-specinheritmetadatawithannotationsmixin)
    * [`fn withLabels(labels)`](#fn-specinheritmetadatawithlabels)
    * [`fn withLabelsMixin(labels)`](#fn-specinheritmetadatawithlabelsmixin)
  * [`obj spec.passwordSecretKeyRef`](#obj-specpasswordsecretkeyref)
    * [`fn withKey(key)`](#fn-specpasswordsecretkeyrefwithkey)
    * [`fn withName(name)`](#fn-specpasswordsecretkeyrefwithname)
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

## Fields

### fn new

```ts
new(name)
```

new returns an instance of ExternalMariaDB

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

"ExternalMariaDBSpec defines the desired state of an External MariaDB"

### fn spec.withHost

```ts
withHost(host)
```

"Hostname of the external MariaDB."

### fn spec.withImage

```ts
withImage(image)
```

"Image name to be used to perform operations on the external MariaDB, for example, for taking backups.\nThe supported format is `<image>:<tag>`. Only MariaDB official images are supported.\nIf not provided, the MariaDB image version be inferred by the operator in runtime. The default MariaDB image will be used in this case,"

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

### fn spec.withPort

```ts
withPort(port)
```

"Port of the external MariaDB."

### fn spec.withUsername

```ts
withUsername(username)
```

"Username is the username to connect to the external MariaDB."

## obj spec.connection

"Connection defines a template to configure a Connection for the external MariaDB."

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

## obj spec.passwordSecretKeyRef

"PasswordSecretKeyRef is a reference to the password to connect to the external MariaDB."

### fn spec.passwordSecretKeyRef.withKey

```ts
withKey(key)
```



### fn spec.passwordSecretKeyRef.withName

```ts
withName(name)
```



## obj spec.tls

"TLS defines the PKI to be used with the external MariaDB."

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

