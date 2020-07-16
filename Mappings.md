http://opaldata.cs.uni-paderborn.de:9200/opal_may/_mapping  
2020-07-16

```JSON
{
  "opal_may": {
    "mappings": {
      "dynamic": "false",
      "properties": {
        "accrualPeriodicity": {
          "type": "keyword"
        },
        "contactPoint": {
          "type": "nested",
          "properties": {
            "adress": {
              "type": "keyword"
            },
            "email": {
              "type": "keyword"
            },
            "name": {
              "type": "keyword"
            },
            "phone": {
              "type": "keyword"
            }
          }
        },
        "creator": {
          "type": "nested",
          "properties": {
            "email": {
              "type": "keyword"
            },
            "name": {
              "type": "text",
              "fields": {
                "keyword": {
                  "type": "keyword"
                }
              },
              "analyzer": "ngram_url_analyzer"
            },
            "uri": {
              "type": "keyword"
            },
            "website": {
              "type": "keyword"
            }
          }
        },
        "dcatIdentifier": {
          "type": "keyword"
        },
        "description": {
          "type": "text",
          "analyzer": "english_text_analyzer"
        },
        "description_de": {
          "type": "text",
          "analyzer": "german_text_analyzer"
        },
        "distributions": {
          "type": "nested",
          "properties": {
            "accessURL": {
              "type": "keyword"
            },
            "byteSize": {
              "type": "long"
            },
            "description": {
              "type": "keyword"
            },
            "downloadURL": {
              "type": "keyword"
            },
            "format": {
              "type": "keyword"
            },
            "issued": {
              "type": "date"
            },
            "license": {
              "type": "nested",
              "properties": {
                "name": {
                  "type": "keyword"
                },
                "uri": {
                  "type": "text",
                  "fields": {
                    "keyword": {
                      "type": "keyword"
                    }
                  },
                  "analyzer": "ngram_url_analyzer"
                }
              }
            },
            "modified": {
              "type": "date"
            },
            "originalURLs": {
              "type": "keyword"
            },
            "rights": {
              "type": "keyword"
            },
            "title": {
              "type": "keyword"
            },
            "uri": {
              "type": "keyword"
            }
          }
        },
        "hasQualityMeasurements": {
          "type": "nested",
          "properties": {
            "isMeasurementOf": {
              "type": "keyword"
            },
            "value": {
              "type": "integer"
            }
          }
        },
        "issued": {
          "type": "date"
        },
        "keywords": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword"
            }
          },
          "analyzer": "english_text_analyzer"
        },
        "keywords_de": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword"
            }
          },
          "analyzer": "german_text_analyzer"
        },
        "landingPage": {
          "type": "keyword"
        },
        "language": {
          "type": "keyword"
        },
        "license": {
          "type": "nested",
          "properties": {
            "name": {
              "type": "keyword"
            },
            "uri": {
              "type": "text",
              "fields": {
                "keyword": {
                  "type": "keyword"
                }
              },
              "analyzer": "ngram_url_analyzer"
            }
          }
        },
        "modified": {
          "type": "date"
        },
        "originalURLs": {
          "type": "keyword"
        },
        "publisher": {
          "type": "nested",
          "properties": {
            "email": {
              "type": "keyword"
            },
            "name": {
              "type": "text",
              "fields": {
                "keyword": {
                  "type": "keyword"
                }
              },
              "analyzer": "ngram_url_analyzer"
            },
            "uri": {
              "type": "keyword"
            },
            "website": {
              "type": "keyword"
            }
          }
        },
        "spatial": {
          "type": "nested",
          "properties": {
            "geometry": {
              "type": "geo_point"
            },
            "tag": {
              "type": "keyword"
            }
          }
        },
        "temporal": {
          "type": "nested",
          "properties": {
            "endDate": {
              "type": "date"
            },
            "startDate": {
              "type": "date"
            }
          }
        },
        "themes": {
          "type": "keyword"
        },
        "title": {
          "type": "text",
          "analyzer": "english_text_analyzer"
        },
        "title_de": {
          "type": "text",
          "analyzer": "german_text_analyzer"
        },
        "uri": {
          "type": "keyword"
        }
      }
    }
  }
}
```