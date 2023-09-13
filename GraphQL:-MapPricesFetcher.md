GraphQL query to fetch destinations from Edinburgh City anywhere in Europe between 02-09-2023 and 30-09-2023.

```bash
curl --location 'https://api.skypicker.com/umbrella/v2/graphql?featureName=MapPricesFetcherQuery' \
--header 'authority: api.skypicker.com' \
--header 'accept: */*' \
--header 'cache-control: no-cache' \
--header 'content-type: application/json' \
--header 'origin: https://www.kiwi.com' \
--header 'pragma: no-cache' \
--header 'referer: https://www.kiwi.com/' \
--header 'sec-fetch-mode: cors' \
--header 'sec-fetch-site: cross-site' \
--header 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36' \
--header 'Cookie: __cf_bm=Vwcq._K7GMGV0UNsgme0i3gPpBe5.ZUh5WtBZhNwU.Y-1694631490-0-ASnWCEkObOOoraH2dNeIySt8OP3lHdxs/pvWeK/4OmLKc93LZtgFk0b9AqMim1luF71StlsvFCbucQwxxORUBFw=' \
--data '{"query":"query MapPricesFetcherQuery(\n  $search: SearchPricesMapInput\n  $filter: ItinerariesFilterInput\n  $options: ItinerariesOptionsInput\n) {\n  itineraryPricesMap(search: $search, filter: $filter, options: $options) {\n    __typename\n    ... on ItineraryPricesMap {\n      map {\n        city {\n          ... on Place {\n            __isPlace: __typename\n            __typename\n            id\n            name\n            gps {\n              lat\n              lng\n            }\n            ... on City {\n              code\n              country {\n                name\n                slugEn\n                region {\n                  continent {\n                    id\n                  }\n                  id\n                }\n                id\n              }\n            }\n            ... on Region {\n              continent {\n                id\n              }\n            }\n            ... on Country {\n              code\n              region {\n                continent {\n                  id\n                }\n                id\n              }\n            }\n          }\n          id\n        }\n        price {\n          amount\n        }\n      }\n    }\n    ... on AppError {\n      error: message\n    }\n  }\n}\n","variables":{"search":{"source":{"ids":["City:edinburgh_gb"]},"destinationGeoBox":{"southWestGeoBoxCorner":{"lat":-19.91287649703297,"lng":-30.104809570313023},"northEastGeoBoxCorner":{"lat":81.63072031113381,"lng":152.00456542968618}},"dates":{"start":"2023-09-02T00:00:00","end":"2023-09-30T23:59:59"},"passengers":{"adults":1}},"filter":{"allowChangeInboundDestination":true,"allowChangeInboundSource":true,"allowDifferentStationConnection":true,"allowReturnFromDifferentCity":false,"allowReturnToDifferentCity":false,"maxStopsCount":0,"transportTypes":["FLIGHT"],"contentProviders":["KIWI"],"limit":15},"options":{"sortBy":"PRICE","mergePriceDiffRule":"INCREASED","partner":"skypicker"}}}'
```