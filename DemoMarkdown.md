# 业务A新增接口

## 接口地址
```
POST /coupon/template/manage/create
```

## 请求参数

| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| couponUseRule | 券使用规则 | 是 | [object] | CouponUseRuleModel |  |  |
| templateName | 模板名称 | 是 | [string] |  |  | 10元代金券 |
| appId | 应用Id | 是 | [string] |  |  | 1001 |
| createUserCode | 创建人用户编号 | 是 | [string] |  |  | S1000125 |
| partnerId | 商户号 | 是 | [string] |  |  | 1864 |
| displayPatternInfo | 券展示配置 | 是 | [object] | DisplayPatternInfoModel |  |  |
| type | 券类型 0:商品券;1:代金券;3:折扣券;4:换购券;5:运费券;7:买M免N券; | 是 | [integer] |  |  | 1 |
| couponSendRule | 券发放规则 | 是 | [object] | CouponSendRuleModel |  |  |
| discountAllocation | 优惠分摊配置 | 否 | [object] | DiscountAllocationModel |  |  |
### CouponUseRuleModel
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| minAmount | 最低消费金额，单位：分 | 是 | [integer] |  | 0 =< value <= 10000000 | 1001 |
| promotionSharing | 是否和促销活动同享：true同享，false不同享（默认） | 否 | [boolean] |  |  | false |
| discountCouponAmount | 折扣券金额配置，券类型为折扣券时必填 | 否 | [object] | DiscountCouponAmount |  |  |
| redeemTimesLimitType | 频次券核销次数周期限制类型（如：限【每日】核销1次） 1：无限制，2：每日，3：每周，4：每月，默认1 无限制 | 否 | [integer] |  | 枚举: [1,2,3,4] | 2 |
| redeemScene | 券核销场景 pickup:自提;delivery:外送;saasmall:微商城 | 是 | [array] | string | 枚举: ["pickup","delivery","saasmall"] | ["delivery","pickup"] |
| freightCouponAmount | 配送券金额配置，券类型为配送券时必填 | 否 | [object] | FreightCouponAmount |  |  |
| limitedRedeemTimes | 核销次数限制类型对应的可核销次数，频次券时有效，默认为最大可核销次数 | 否 | [integer] |  |  | 1 |
| maxRedeemTimes | 最大可核销次数，大于1时为频次券， 默认1次 | 否 | [integer] |  |  | 30 |
| mnCouponAmount | 买M免N券优惠配置，券类型为买M免N券时必填 | 否 | [object] | MnCouponAmount |  |  |
| cashCouponAmount | 代金券金额配置，券类型为代金券时必填 | 否 | [object] | CashCouponAmount |  |  |
| appList | 可用的应用列表，最多可指定3个应用 | 是 | [array] | null |  |  |
| couponProductLimit | 可用商品限制。代金券、折扣券默认无限制；商品券、换购券、买M免N券必填；配送券不支持 | 否 | [object] | CouponProductLimitRule |  |  |
| exchangeCouponAmount | 换购券金额配置，券类型为换购券时必填 | 否 | [object] | ExchangeCouponAmount |  |  |
| couponAvailableTime | 核销时间限制 | 是 | [object] | CouponAvailableTime |  |  |
| couponStoreLimit | 核销门店限制，默认无限制 | 否 | [object] | CouponStoreLimitRule |  |  |
### DiscountCouponAmount
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| singleProduct | 是否单品折扣券，默认否 | 否 | [boolean] |  |  | false |
| discountPercent | 折扣百分比，例如：86为八六折 | 是 | [integer] |  | 1 =< value <= 99 | 80 |
| maxDiscountAmount | 折扣券最大优惠金额（分） | 是 | [integer] |  | 1 =< value <= 10000000 | 1000 |
### FreightCouponAmount
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| discountAmount | 券抵扣金额，优惠方式为部分减免时必填，单位为分 | 否 | [integer] |  | 1 =< value <= 10000000 | 1000 |
| discountType | 优惠方式 1：免配送费；2：部分减免 | 是 | [integer] |  | 枚举: [1,2] | 2 |
### MnCouponAmount
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| freeNumber | 买M免N券的免费商品数量，必须小于购买数量 | 是 | [integer] |  | 1 =< value | 1 |
| buyNumber | 买M免N券购买数量 | 是 | [integer] |  | 1 =< value | 3 |
| discountType | 优惠方式 21：免价格最低商品；22：免价格最高商品 | 是 | [integer] |  | 枚举: [21,22] | 21 |
### CashCouponAmount
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| discountAmount | 券面值，单位为分 | 是 | [integer] |  | 1 =< value <= 10000000 | 1000 |
### CouponProductLimitRule
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| productLimit | 商品限制列表，商品券，换购券，买M免N券必传。换购券和买M免N券只能指定可用商品。代金券、折扣券不传默认无限制。运费券不能指定商品 | 否 | [object] | BlackWhiteListModel«string» |  |  |
| productScopeDesc | 商品适用范围文案说明 | 是 | [string] |  |  | 全场通用 |
### BlackWhiteListModel«string»
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| list | 如果有可用或不可用限制，列表中为对应限制元素 | 否 | [array] | string |  | [] |
| type | 可用或不可用类型 | 是 | [string] |  | 枚举: ["NONE","BLACK","WHITE"] | NONE |
### ExchangeCouponAmount
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| exchangePrice | 单品换购价，单位为分 | 是 | [integer] |  | 1 =< value <= 10000000 | 1000 |
### CouponAvailableTime
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| availableTimePeriod | 当天可用时间段，null为无配置 | 否 | [array] | null |  |  |
| effectiveDays | 固定时长有效期类型的券，生效后几天内有效 | 否 | [integer] |  | 1 =< value | 7 |
| availableEndTime | 有效结束时间 | 是 | [string] |  |  | 2022-12-31 23:59:59 |
| availableWeekDay | 周几限制，如[0,1,3,5] 代表周日、周一、三、五可用。null为无配置 | 否 | [array] | integer |  | [0,1,3,5] |
| availableBeginTime | 有效期开始时间 | 是 | [string] |  |  | 2022-01-31 00:00:00 |
| waitDaysAfterReceive | 固定时长有效期类型的券，领取后等待生效天数，0代表立即生效。不传默认0。当effectiveDays字段存在时有效 | 否 | [integer] |  | 0 =< value | 0 |
### CouponStoreLimitRule
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| storeChannelLimitType | 门店或渠道限制类型，1：门店限制，2：渠道限制 | 是 | [integer] |  | 枚举: [1,2] | 1 |
| channelLimit | 渠道限制信息，有渠道限制时必传 | 否 | [object] | BlackWhiteListModel«ChannelModel» |  |  |
| storeLimitType | 门店限制类型，当“门店或渠道限制类型”为“门店限制”时有效 1：无限制；2：部分门店；3：发券时指定门店 | 否 | [integer] |  | 枚举: [1,2,3] | 1 |
| storeLimit | 门店限制信息，门店限制类型为部分门店时必传，渠道限制时，此处只可以指定渠道下的不可用门店 | 否 | [object] | BlackWhiteListModel«string» |  |  |
| storeScopeDesc | 门店适用范围文案说明 | 是 | [string] |  |  | 全部门店可用 |
### BlackWhiteListModel«ChannelModel»
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| list | 如果有可用或不可用限制，列表中为对应限制元素 | 否 | [array] | null |  | [] |
| type | 可用或不可用类型 | 是 | [string] |  | 枚举: ["NONE","BLACK","WHITE"] | NONE |
### DisplayPatternInfoModel
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| templateDesc | 优惠券使用规则描述,500字以内 | 是 | [string] |  |  | 满10.01减10元代金券，全部门店全部商品可用哦 |
| logo | 券logo | 是 | [string] |  |  | https://xxxxxxxx |
### CouponSendRuleModel
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| sendStartTime | 领券开始时间 | 是 | [string] |  |  | 2022-01-01 00:00:00 |
| sendEndTime | 领券结束时间 | 是 | [string] |  |  | 2022-01-31 23:59:59 |
### DiscountAllocationModel
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| platformDiscount | 总部分摊金额，单位：分（折扣券为比例，80代表80%） | 否 | [integer] |  |  |  |
| supplierDiscount | 供应商分摊金额，单位：分（折扣券为比例，80代表80%） | 否 | [integer] |  |  |  |
| merchantDiscount | 门店分摊金额，单位：分（折扣券为比例，80代表80%） | 否 | [integer] |  |  |  |

## 返回参数

| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| result |  | 否 | [object] | TemplateCreateResponse |  |  |
| message |  | 否 | [string] |  |  |  |
| status |  | 否 | [boolean] |  |  |  |
| statusCode |  | 否 | [string] |  |  |  |
### TemplateCreateResponse
| 参数名                                                                | 说明                                                        | 必填             | 类型             | 值可能性             | 限制    | 示例 |
|:-------------------------------------------------------------------|:----------------------------------------------------------|:---------------|:---------------|:-----------------|:-------|:----------|
| templateCode | 模板编号 | 是 | [string] |  |  | V1649848045986096 |
## 示例

#### 请求
```json
{
	"couponUseRule":{
		"minAmount":1001,
		"promotionSharing":false,
		"discountCouponAmount":{
			"singleProduct":false,
			"discountPercent":80,
			"maxDiscountAmount":1000
		},
		"redeemTimesLimitType":2,
		"redeemScene":[
			"delivery",
			"pickup"
		],
		"freightCouponAmount":{
			"discountAmount":1000,
			"discountType":2
		},
		"limitedRedeemTimes":1,
		"maxRedeemTimes":30,
		"mnCouponAmount":{
			"freeNumber":1,
			"buyNumber":3,
			"discountType":21
		},
		"cashCouponAmount":{
			"discountAmount":1000
		},
		"appList":[
			{
				"appName":"测试小程序",
				"appId":"wxda4fabd635db6b80"
			}
		],
		"couponProductLimit":{
			"productLimit":{
				"list":[],
				"type":"NONE"
			},
			"productScopeDesc":"全场通用"
		},
		"exchangeCouponAmount":{
			"exchangePrice":1000
		},
		"couponAvailableTime":{
			"availableTimePeriod":[
				{
					"beginTime":0,
					"endTime":86399
				}
			],
			"effectiveDays":7,
			"availableEndTime":"2022-12-31 23:59:59",
			"availableWeekDay":[
				0,
				1,
				3,
				5
			],
			"availableBeginTime":"2022-01-31 00:00:00",
			"waitDaysAfterReceive":0
		},
		"couponStoreLimit":{
			"storeChannelLimitType":1,
			"channelLimit":{
				"list":[
					{
						"channelName":"荆州渠道",
						"channelId":"3d292c33-0a63-44d3-9aed-62944a145dd3",
						"channelCode":"jz055"
					}
				],
				"type":"NONE"
			},
			"storeLimitType":1,
			"storeLimit":{
				"list":[],
				"type":"NONE"
			},
			"storeScopeDesc":"全部门店可用"
		}
	},
	"templateName":"10元代金券",
	"appId":"1001",
	"createUserCode":"S1000125",
	"partnerId":"1864",
	"displayPatternInfo":{
		"templateDesc":"满10.01减10元代金券，全部门店全部商品可用哦",
		"logo":"https://xxxxxxxx"
	},
	"type":1,
	"couponSendRule":{
		"sendStartTime":"2022-01-01 00:00:00",
		"sendEndTime":"2022-01-31 23:59:59"
	},
	"discountAllocation":{
		"platformDiscount":0,
		"supplierDiscount":0,
		"merchantDiscount":0
	}
}
```

## 响应
```json
{
	"result":{
		"templateCode":"V1649848045986096"
	},
	"message":"成功",
	"status":true,
	"statusCode":"100"
}
```

