# \DomainApi

All URIs are relative to *https://www.pidginhost.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**domain_domain_cancel_create**](DomainApi.md#domain_domain_cancel_create) | **POST** /api/domain/domain/{domain}/cancel/ | 
[**domain_domain_check_availability_create**](DomainApi.md#domain_domain_check_availability_create) | **POST** /api/domain/domain/check-availability/ | 
[**domain_domain_check_availability_retrieve**](DomainApi.md#domain_domain_check_availability_retrieve) | **GET** /api/domain/domain/check-availability/ | 
[**domain_domain_contacts_create**](DomainApi.md#domain_domain_contacts_create) | **POST** /api/domain/domain/{domain}/contacts/ | 
[**domain_domain_create**](DomainApi.md#domain_domain_create) | **POST** /api/domain/domain/ | 
[**domain_domain_dns_create**](DomainApi.md#domain_domain_dns_create) | **POST** /api/domain/domain/{domain}/dns/ | 
[**domain_domain_dns_destroy**](DomainApi.md#domain_domain_dns_destroy) | **DELETE** /api/domain/domain/{domain}/dns/{name}/ | 
[**domain_domain_dns_list**](DomainApi.md#domain_domain_dns_list) | **GET** /api/domain/domain/{domain}/dns/ | 
[**domain_domain_list**](DomainApi.md#domain_domain_list) | **GET** /api/domain/domain/ | 
[**domain_domain_nameservers_create**](DomainApi.md#domain_domain_nameservers_create) | **POST** /api/domain/domain/{domain}/nameservers/ | 
[**domain_domain_partial_update**](DomainApi.md#domain_domain_partial_update) | **PATCH** /api/domain/domain/{domain}/ | 
[**domain_domain_renew_create**](DomainApi.md#domain_domain_renew_create) | **POST** /api/domain/domain/{domain}/renew/ | 
[**domain_domain_retrieve**](DomainApi.md#domain_domain_retrieve) | **GET** /api/domain/domain/{domain}/ | 
[**domain_domain_transfer_ro_domain_create**](DomainApi.md#domain_domain_transfer_ro_domain_create) | **POST** /api/domain/domain/transfer-ro-domain/ | 
[**domain_domain_update**](DomainApi.md#domain_domain_update) | **PUT** /api/domain/domain/{domain}/ | 
[**domain_registrants_create**](DomainApi.md#domain_registrants_create) | **POST** /api/domain/registrants/ | 
[**domain_registrants_destroy**](DomainApi.md#domain_registrants_destroy) | **DELETE** /api/domain/registrants/{id}/ | 
[**domain_registrants_list**](DomainApi.md#domain_registrants_list) | **GET** /api/domain/registrants/ | 
[**domain_registrants_partial_update**](DomainApi.md#domain_registrants_partial_update) | **PATCH** /api/domain/registrants/{id}/ | 
[**domain_registrants_retrieve**](DomainApi.md#domain_registrants_retrieve) | **GET** /api/domain/registrants/{id}/ | 
[**domain_registrants_update**](DomainApi.md#domain_registrants_update) | **PUT** /api/domain/registrants/{id}/ | 
[**domain_tld_catalog_retrieve**](DomainApi.md#domain_tld_catalog_retrieve) | **GET** /api/domain/tld/catalog/ | 
[**domain_tld_list**](DomainApi.md#domain_tld_list) | **GET** /api/domain/tld/ | 
[**domain_tld_retrieve**](DomainApi.md#domain_tld_retrieve) | **GET** /api/domain/tld/{id}/ | 



## domain_domain_cancel_create

> models::DomainCancelResponse domain_domain_cancel_create(domain)


Cancel the service associated with this domain.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |

### Return type

[**models::DomainCancelResponse**](DomainCancelResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_check_availability_create

> models::DomainAvailability domain_domain_check_availability_create(check_availability_request)


Manage your domains

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**check_availability_request** | [**CheckAvailabilityRequest**](CheckAvailabilityRequest.md) |  | [required] |

### Return type

[**models::DomainAvailability**](DomainAvailability.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_check_availability_retrieve

> models::DomainAvailability domain_domain_check_availability_retrieve(domain)


Manage your domains

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** | Domain with tld, ex: example.com | [required] |

### Return type

[**models::DomainAvailability**](DomainAvailability.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_contacts_create

> models::ContactsUpdateResponse domain_domain_contacts_create(domain, contacts_update_request)


Update a contact from a saved registrant. The current address must confirm email changes.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**contacts_update_request** | [**ContactsUpdateRequest**](ContactsUpdateRequest.md) |  | [required] |

### Return type

[**models::ContactsUpdateResponse**](ContactsUpdateResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_create

> models::DomainCreate domain_domain_create(domain_create_request)


Manage your domains

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain_create_request** | [**DomainCreateRequest**](DomainCreateRequest.md) |  | [required] |

### Return type

[**models::DomainCreate**](DomainCreate.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_dns_create

> models::DnsGlue domain_domain_dns_create(domain, dns_glue_request)


List or upsert glue / personal-DNS records (child nameserver hosts) for this domain. POST body: ``{\"name\": \"ns1\", \"ip\": \"1.2.3.4\", \"ip2\": \"\"}``.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**dns_glue_request** | [**DnsGlueRequest**](DnsGlueRequest.md) |  | [required] |

### Return type

[**models::DnsGlue**](DNSGlue.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_dns_destroy

> domain_domain_dns_destroy(domain, name)


Delete a glue / personal-DNS record (and deregister the nameserver host at the registrar).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**name** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_dns_list

> models::PaginatedDnsGlueList domain_domain_dns_list(domain, page)


List or upsert glue / personal-DNS records (child nameserver hosts) for this domain. POST body: ``{\"name\": \"ns1\", \"ip\": \"1.2.3.4\", \"ip2\": \"\"}``.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**page** | Option<**i32**> | A page number within the paginated result set. |  |

### Return type

[**models::PaginatedDnsGlueList**](PaginatedDNSGlueList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_list

> models::PaginatedDomainList domain_domain_list(page, status_group)


Manage your domains

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**page** | Option<**i32**> | A page number within the paginated result set. |  |
**status_group** | Option<**String**> | Filter by the account service status before pagination; ordered by expiry, then ID. |  |

### Return type

[**models::PaginatedDomainList**](PaginatedDomainList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_nameservers_create

> models::NameserversUpdateResponse domain_domain_nameservers_create(domain, nameservers_update_request)


Update nameservers for this domain.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**nameservers_update_request** | [**NameserversUpdateRequest**](NameserversUpdateRequest.md) |  | [required] |

### Return type

[**models::NameserversUpdateResponse**](NameserversUpdateResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_partial_update

> models::Domain domain_domain_partial_update(domain, patched_domain_request)


Manage your domains

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**patched_domain_request** | Option<[**PatchedDomainRequest**](PatchedDomainRequest.md)> |  |  |

### Return type

[**models::Domain**](Domain.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_renew_create

> models::RenewDomain domain_domain_renew_create(domain, renew_domain_request)


Manage your domains

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**renew_domain_request** | [**RenewDomainRequest**](RenewDomainRequest.md) |  | [required] |

### Return type

[**models::RenewDomain**](RenewDomain.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_retrieve

> models::Domain domain_domain_retrieve(domain)


Manage your domains

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |

### Return type

[**models::Domain**](Domain.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_transfer_ro_domain_create

> models::TransferRoDomain domain_domain_transfer_ro_domain_create(transfer_ro_domain_request)


Manage your domains

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**transfer_ro_domain_request** | [**TransferRoDomainRequest**](TransferRoDomainRequest.md) |  | [required] |

### Return type

[**models::TransferRoDomain**](TransferRoDomain.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_domain_update

> models::Domain domain_domain_update(domain, domain_request)


Manage your domains

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain** | **String** |  | [required] |
**domain_request** | Option<[**DomainRequest**](DomainRequest.md)> |  |  |

### Return type

[**models::Domain**](Domain.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_registrants_create

> models::DomainRegistrant domain_registrants_create(domain_registrant_request)


Manage your domain registrant views

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**domain_registrant_request** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | [required] |

### Return type

[**models::DomainRegistrant**](DomainRegistrant.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_registrants_destroy

> domain_registrants_destroy(id)


Manage your domain registrant views

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_registrants_list

> models::PaginatedDomainRegistrantList domain_registrants_list(page)


Manage your domain registrant views

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**page** | Option<**i32**> | A page number within the paginated result set. |  |

### Return type

[**models::PaginatedDomainRegistrantList**](PaginatedDomainRegistrantList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_registrants_partial_update

> models::DomainRegistrant domain_registrants_partial_update(id, patched_domain_registrant_request)


Manage your domain registrant views

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**patched_domain_registrant_request** | Option<[**PatchedDomainRegistrantRequest**](PatchedDomainRegistrantRequest.md)> |  |  |

### Return type

[**models::DomainRegistrant**](DomainRegistrant.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_registrants_retrieve

> models::DomainRegistrant domain_registrants_retrieve(id)


Manage your domain registrant views

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |

### Return type

[**models::DomainRegistrant**](DomainRegistrant.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_registrants_update

> models::DomainRegistrant domain_registrants_update(id, domain_registrant_request)


Manage your domain registrant views

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** |  | [required] |
**domain_registrant_request** | [**DomainRegistrantRequest**](DomainRegistrantRequest.md) |  | [required] |

### Return type

[**models::DomainRegistrant**](DomainRegistrant.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_tld_catalog_retrieve

> models::TldCatalog domain_tld_catalog_retrieve()


Registration catalog uses exactly the registrar/prices used by create.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::TldCatalog**](TLDCatalog.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_tld_list

> models::PaginatedTldList domain_tld_list(page)


Manage your TLDs

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**page** | Option<**i32**> | A page number within the paginated result set. |  |

### Return type

[**models::PaginatedTldList**](PaginatedTLDList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## domain_tld_retrieve

> models::Tld domain_tld_retrieve(id)


Manage your TLDs

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i32** | A unique integer value identifying this top level domain. | [required] |

### Return type

[**models::Tld**](TLD.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

