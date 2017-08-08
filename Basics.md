To add data to couchDB:  
`curl -H 'Content-Type: application/json' -X POST "localhost:5984/cvrjsondata" -d @cvr_data.json`

Flask app:  
`export FLASK_APP=portalFlask.py`  
`export DASH_SETTINGS=dashboard.properties`  
`flask run`  

This stuff should be set up in fouton:  
http://127.0.0.1:5984/_utils/database.html?cvrjsondata/_design/get_data/_view/all_sample_data
`function(doc) {`
    `for(result_id in doc['results']) {`
        `result = doc['results'][result_id]`

        `var meta = result['meta-data'];`
        `var cnv_intragenic = result['cnv-intragenic-variants'];`
        `var cnv = result['cnv-variants'];`
        `var snp_indel_exonic = result['snp-indel-exonic'];`
        `var snp_indel_exonic_np = result['snp-indel-exonic-np'];`
        `var snp_indel_silent = result['snp-indel-silent'];`
        `var snp_indel_silent_np = result['snp-indel-silent-np'];`
        `var sv_variants = result['sv-variants'];`
        `var segment_data = result['segment-data'];`

        `emit([meta['dmp_sample_id'], "meta-data"], meta);`
        `emit([meta['dmp_sample_id'], "cnv-intragenic-variants"], cnv_intragenic);`
        `emit([meta['dmp_sample_id'], "cnv-variants"], cnv);`
        `emit([meta['dmp_sample_id'], "snp-indel-exonic"], snp_indel_exonic);`
        `emit([meta['dmp_sample_id'], "snp-indel-exonic-np"], snp_indel_exonic_np);`
        `emit([meta['dmp_sample_id'], "snp-indel-silent"], snp_indel_silent);`
        `emit([meta['dmp_sample_id'], "snp-indel-silent-np"], snp_indel_silent_np);`
        `emit([meta['dmp_sample_id'], "sv-variants"], sv_variants);`
        `emit([meta['dmp_sample_id'], "segment-data"], segment_data);`
    `}`
`}`

http://127.0.0.1:5984/_utils/database.html?cvrjsondata/_design/get_data/_view/dmp_ids  
`function(doc) {`
      `for(result_id in doc['results']) {`
            `result = doc['results'][result_id]`

            `var meta = result['meta-data'];`
        `emit(null, meta['dmp_sample_id']);`
    `}`
`}`


To query in browser:
`http://localhost:5984/cvrjsondata/_design/get_data/_view/all_sample_data?startkey=[%22P-0010978-T02-IM5%22]&endkey=[%22P-0010978-T02-IM5%22,{}]`