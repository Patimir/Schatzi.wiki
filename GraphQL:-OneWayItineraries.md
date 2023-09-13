GraphQL query to fetch all flights from Edinburgh City to Bratislava & Belfast between 02-09-2023 and 30-09-2023

```bash
curl --location 'https://api.skypicker.com/umbrella/v2/graphql?featureName=SearchOneWayItinerariesQuery' \
--header 'authority: api.skypicker.com' \
--header 'accept: */*' \
--header 'accept-language: en-US,en;q=0.9,sk;q=0.8,cs;q=0.7' \
--header 'cache-control: no-cache' \
--header 'content-type: application/json' \
--header 'dnt: 1' \
--header 'kw-skypicker-visitor-uniqid: 6a37f8ee-fefa-4f85-9418-186da0cd55d8' \
--header 'kw-umbrella-token: e865d2bf760d9789394ee5ce2960128a6720ac47264e90af1d0c831f1668f1f2' \
--header 'origin: https://www.kiwi.com' \
--header 'pragma: no-cache' \
--header 'referer: https://www.kiwi.com/' \
--header 'sec-ch-ua: "Chromium";v="116", "Not)A;Brand";v="24", "Google Chrome";v="116"' \
--header 'sec-ch-ua-mobile: ?0' \
--header 'sec-ch-ua-platform: "macOS"' \
--header 'sec-fetch-dest: empty' \
--header 'sec-fetch-mode: cors' \
--header 'sec-fetch-site: cross-site' \
--header 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36' \
--header 'Cookie: __cf_bm=Vwcq._K7GMGV0UNsgme0i3gPpBe5.ZUh5WtBZhNwU.Y-1694631490-0-ASnWCEkObOOoraH2dNeIySt8OP3lHdxs/pvWeK/4OmLKc93LZtgFk0b9AqMim1luF71StlsvFCbucQwxxORUBFw=' \
--data '{"query":"query SearchOneWayItinerariesQuery(\n  $search: SearchOnewayInput\n  $filter: ItinerariesFilterInput\n  $options: ItinerariesOptionsInput\n) {\n  onewayItineraries(search: $search, filter: $filter, options: $options) {\n    __typename\n    ... on AppError {\n      error: message\n    }\n    ... on Itineraries {\n      metadata {\n        ...WeekDaysFilter_data\n        itinerariesCount\n      }\n      itineraries {\n        __typename\n        ... on ItineraryOneWay {\n          ... on Itinerary {\n            priceEur {\n              amount\n            }\n          }\n          sector {\n            sectorSegments {\n              segment {\n                source {\n                  localTime\n                  utcTime\n                  station {\n                    id\n                    name\n                    code\n                    gps {\n                      lat\n                      lng\n                    }\n                    city {\n                      name\n                      id\n                    }\n                    country {\n                      code\n                      id\n                    }\n                  }\n                }\n                destination {\n                  localTime\n                  utcTime\n                  station {\n                    id\n                    name\n                    code\n                    gps {\n                      lat\n                      lng\n                    }\n                    city {\n                      name\n                      id\n                    }\n                    country {\n                      code\n                      id\n                    }\n                  }\n                }\n                duration\n                type\n                code\n                carrier {\n                  id\n                  name\n                }\n              }\n            }\n            duration\n          }\n          lastAvailable {\n            seatsLeft\n          }\n        }\n      }\n    }\n  }\n}\n\nfragment WeekDaysFilter_data on ItinerariesMetadata {\n  inboundDays\n  outboundDays\n}\n","variables":{"search":{"itinerary":{"source":{"ids":["City:edinburgh_gb"]},"destination":{"ids":["City:bratislava_sk","City:belfast_gb"]},"outboundDepartureDate":{"start":"2023-09-02T00:00:00","end":"2023-09-30T23:59:59"}},"passengers":{"adults":1}},"filter":{"allowChangeInboundDestination":true,"allowChangeInboundSource":true,"allowDifferentStationConnection":true,"enableSelfTransfer":true,"enableThrowAwayTicketing":true,"enableTrueHiddenCity":true,"maxStopsCount":0,"transportTypes":["FLIGHT"],"contentProviders":["KIWI"],"flightsApiLimit":25,"limit":30},"options":{"sortBy":"PRICE","mergePriceDiffRule":"INCREASED","partner":"skypicker"}}}'
```