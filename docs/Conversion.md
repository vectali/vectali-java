

# Conversion


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**svg** | **String** |  |  |
|**format** | [**FormatEnum**](#FormatEnum) |  |  |
|**conversionId** | **UUID** |  |  |
|**processingMs** | **Integer** |  |  |
|**paths** | **Integer** | Artwork path count, excluding clipping paths, masks, definitions and seam helpers. Not a quality score. |  |
|**optimizedBytes** | **Integer** |  |  |
|**allowanceUsedThisCall** | [**AllowanceUsedThisCallEnum**](#AllowanceUsedThisCallEnum) |  |  [optional] |
|**reusedResult** | **Boolean** |  |  [optional] |



## Enum: FormatEnum

| Name | Value |
|---- | -----|
| SVG | &quot;svg&quot; |



## Enum: AllowanceUsedThisCallEnum

| Name | Value |
|---- | -----|
| NUMBER_0 | 0 |
| NUMBER_1 | 1 |



