
[Doctr][] has [many advantages over ReadTheDocs](Documentation-Hosting#Advantages-of-Doctr-compared-to-ReadTheDocs). However, out of the box, it does not have any way to show the documentation for different releases, the way ReadTheDocs does with its "version menu".

![Doctr versions-menu screenshot](screenshot/doctr_menu.png "A versions menu in Doctr")

A similar version menu, looking like the above screenshot (from the [`krotov` project](https://qucontrol.github.io/krotov)), can be generated through an interplay of different scripts:

*   **[`version-menu.js`](https://github.com/goerz/cookiecutter-pypackage/blob/master/tests/examples/default/python_boilerplate/docs/_static/version-menu.js)**

    This file [included in every rendered html page](https://github.com/goerz/cookiecutter-pypackage/blob/9c5cf7bf469a6901973bad358d30e00fbd8eb2dc/tests/examples/default/python_boilerplate/docs/conf.py#L211) to produce the versions menu based on information in a file `versions.json` in root of the `gh-pages` branch.

    An example `versions.json` file is:

    ~~~json
    {
      "folders": [ "master", "v0.1.0", "v0.2.0", "v0.3.0", "v0.4.0", "v0.4.1", "v0.5.0", "v1.0.0" ],
      "labels": {
        "master": "master (dev)",
        "v0.1.0": "v0.1.0", "v0.2.0": "v0.2.0", "v0.3.0": "v0.3.0", "v0.4.0": "v0.4.0", "v0.4.1": "v0.4.1", "v0.5.0": "v0.5.0",
        "v1.0.0": "v1.0.0 (latest release)"
      },
      "versions": [ "master", "v0.1.0", "v0.2.0", "v0.3.0", "v0.4.0", "v0.4.1", "v0.5.0", "v1.0.0" ],
      "hidden": [],
      "outdated": [ "v0.1.0", "v0.2.0", "v0.3.0", "v0.4.0", "v0.4.1", "v0.5.0" ],
      "unreleased": [
        "master"
      ],
      "latest_release": "v1.0.0",
      "downloads": {
        "master": [], "v0.1.0": [], "v0.2.0": [], "v0.3.0": [], "v0.4.0": [], "v0.4.1": [], "v0.5.0": [],
        "v1.0.0": [
          [ "pdf", "https://dl.bintray.com/qucontrol/krotov/krotov-v1.0.0.pdf" ],
          [ "htmlzip", "https://dl.bintray.com/qucontrol/krotov/krotov-v1.0.0.zip" ]
        ]
      }
    }
    ~~~

    The versions-menu in the screenshot contains the following:

    *   For every `folder` not in `hidden`, the corresponding label (in bold, if viewing a file inside the folder, and as a link to the corresponding current page in the other version folders otherwise)
    *   For the current folder, any defined links in `downloads`
    *   Links to the project on Github and the issue tracker
    *   If the current folder is in the `unreleased` or `outdated` lists, inject a warning into the page that links to the `latest_release`.

*   **[`doctr_post_process.py`](https://github.com/goerz/cookiecutter-pypackage/blob/master/tests/examples/default/python_boilerplate/.travis/doctr_post_process.py)**

    This script is [called during `doctr deploy`](https://github.com/goerz/cookiecutter-pypackage/blob/9c5cf7bf469a6901973bad358d30e00fbd8eb2dc/tests/examples/default/python_boilerplate/.travis/doctr_build.sh#L120-L122) to generate the above `versions.json` file. It works in conjunction with [`versions.py`](https://github.com/goerz/cookiecutter-pypackage/blob/master/tests/examples/default/python_boilerplate/.travis/versions.py).

    It looks for all subfolders in the `gh-pages` branch. The names of these folders are assumed to correspond to git tags or branch names. That means that for release versions, the tag name should be something like `v0.1.0`. The most current of these (non-pre-)releases (according to [PEP 440][] / [`parse_version`][parse_version]) is detected as the `latest_release`. All other releases will be detected as `outdated`. Non-releases (e.g. `master`) or pre-releases will be detected as `unreleased`.

    For every folder, download links are read from a text file `_downloads` directly inside that folder, if it exists. The labels for the download links are derived from the file extension (the part of the URL after the last dot).

    It also verifies that there is a `.nojekyll` file in the `gh-pages` root (to avoid problems with folders whose names start with underscores) and writes an `index.html` the redirects to the default folder (the current `latest_release` or `master` if there has not been a release)

*   **[`doctr_build.sh`][doctr_build_sh]**

    This script is called in [`.travis.yml`](https://github.com/goerz/cookiecutter-pypackage/blob/9c5cf7bf469a6901973bad358d30e00fbd8eb2dc/tests/examples/default/python_boilerplate/.travis.yml#L61) to build the documentation and [generate download links](#generate-download-links) (in the `_downloads` file)


## Generate download links

The [`doctr_build.sh`][doctr_build_sh] script handles building the documentation both in HTML format as well binary artifacts such as a pdf, epub, or zipped-html versions of the documentation. It is not recommended to include these binary artifacts in `gh-pages`. Git is not great at handling binary files, and these artifacts can quickly blow up your repository size. Instead, the `doctr_build.sh` script should upload the artifacts to some suitable provider, and append the resulting download link to the `_downloads` file in `gh-pages`.

One recommended provider is [Bintray][]. Another possibility is to attach the documentation artifacts to [Github releases][].

### Uploading to Bintray

[Bintray][] has a generous free account for open source project. Create an account there, and set up a "repo" and "package" mirroring the names of the Github project.

Uploading to Bintray requires to [set the `BINTRAY_USER`, `BINTRAY_SUBJECT`, `BINTRAY_REPO`, `BINTRAY_PACKAGE` and `BINTRAY_TOKEN` environment variables in `.travis.yml`](https://github.com/goerz/cookiecutter-pypackage/blob/9c5cf7bf469a6901973bad358d30e00fbd8eb2dc/%7B%7Bcookiecutter.project_slug%7D%7D/.travis.yml#L44-L59). In `doctr_build.sh`, you [can verify that these environment variables are set correctly](https://github.com/goerz/cookiecutter-pypackage/blob/a89a4e80e01be05aee8fb44d724fdee767b6cc7b/%7B%7Bcookiecutter.project_slug%7D%7D/.travis/doctr_build.sh#L15-L35):

~~~bash
if [ ! -z "$TRAVIS" ] && [ "$TRAVIS_EVENT_TYPE" != "pull_request" ]; then
    echo "## Check bintray status"
    # We *always* do this check: we don't just want to find out about
    # authentication errors when making a release
    if [ -z "$BINTRAY_USER" ]; then
        echo "BINTRAY_USER must be set" && sync && exit 1
    fi
    if [ -z "$BINTRAY_TOKEN" ]; then
        echo "BINTRAY_TOKEN must be set" && sync && exit 1
    fi
    if [ -z "$BINTRAY_PACKAGE" ]; then
        echo "BINTRAY_PACKAGE must be set" && sync && exit 1
    fi
    url="https://api.bintray.com/repos/$BINTRAY_SUBJECT/$BINTRAY_REPO/packages"
    response=$(curl --user "$BINTRAY_USER:$BINTRAY_TOKEN" "$url")
    if [ -z "${response##*$BINTRAY_PACKAGE*}" ]; then
        echo "Bintray OK: $url -> $response"
    else
        echo "Error: Cannot find $BINTRAY_PACKAGE in $url: $response" && sync && exit 1
    fi
fi
~~~

Then *only when deploying the documentation of a tagged release*, and assuming the documentation artifacts have been generated in `docs/_build/artifacts`, the [following code uploads them](https://github.com/goerz/cookiecutter-pypackage/blob/9c5cf7bf469a6901973bad358d30e00fbd8eb2dc/%7B%7Bcookiecutter.project_slug%7D%7D/.travis/doctr_build.sh#L127-L148):

~~~bash
echo "Upload artifacts to bintray"
for filename in docs/_build/artifacts/*; do
    url="https://api.bintray.com/content/$BINTRAY_SUBJECT/$BINTRAY_REPO/$BINTRAY_PACKAGE/$TRAVIS_TAG/$(basename $filename)"
    echo "Uploading $filename artifact to $url"
    response=$(curl --upload-file "$filename" --user "$BINTRAY_USER:$BINTRAY_TOKEN" "$url")
    if [ -z "${response##*success*}" ]; then
        echo "Uploaded $filename: $response"
        echo "https://dl.bintray.com/$BINTRAY_SUBJECT/$BINTRAY_REPO/$(basename $filename)" >> docs/_build/html/_downloads
    else
        echo "Error: Failed to upload $filename: $response" && sync && exit 1
    fi
done
echo "Publishing release on bintray"
url="https://api.bintray.com/content/$BINTRAY_SUBJECT/$BINTRAY_REPO/$BINTRAY_PACKAGE/$TRAVIS_TAG/publish"
response=$(curl --request POST --user "$BINTRAY_USER:$BINTRAY_TOKEN" "$url")
if [ -z "${response##*files*}" ]; then
    echo "Finished bintray release : $response"
else
    echo "Error: Failed publish release on bintray: $response" && sync && exit 1
fi
~~~

### Uploading to Github Releases

Attaching files to a Github release [requires a `GITHUB_TOKEN` for authorization in the `.travis.yml` file](https://github.com/goerz/cookiecutter-pypackage/blob/9c5cf7bf469a6901973bad358d30e00fbd8eb2dc/%7B%7Bcookiecutter.project_slug%7D%7D/.travis.yml#L35-L41).
Note that such a token has very broad authorization to *all* repositories for a particular user account. If you use such a token, you might as well use it also for deploying Doctr (in lieu of the more [fine-tuned deploy key](https://drdoctr.github.io/#faq)).

In `doctr_build.sh`, the `GITHUB_TOKEN` [can be verified as](https://github.com/goerz/cookiecutter-pypackage/blob/a89a4e80e01be05aee8fb44d724fdee767b6cc7b/%7B%7Bcookiecutter.project_slug%7D%7D/.travis/doctr_build.sh#L41-L51)

~~~bash
if [ ! -z "$TRAVIS" ] && [ "$TRAVIS_EVENT_TYPE" != "pull_request" ]; then
    echo "## Check GITHUB_TOKEN status"
    # We *always* do this check: we don't just want to find out about
    # authentication errors when making a release
    if [ -z "$GITHUB_TOKEN" ]; then
        echo "GITHIB_TOKEN must be set" && sync && exit 1
    fi
    GH_AUTH_HEADER="Authorization: token $GITHUB_TOKEN"
    url="https://api.github.com/repos/$TRAVIS_REPO_SLUG"
    curl -o /dev/null -sH "$AUTH" "$url" || { echo "Error: Invalid repo, token or network issue!";  sync; exit 1; }
fi
~~~

Then, for tagged releases where the documentation artifacts have been built in `docs/_build/artifacts`, [the files can be uploaded with](https://github.com/goerz/cookiecutter-pypackage/blob/9c5cf7bf469a6901973bad358d30e00fbd8eb2dc/%7B%7Bcookiecutter.project_slug%7D%7D/.travis/doctr_build.sh#L100-L121):

~~~bash
url="https://api.github.com/repos/$TRAVIS_REPO_SLUG/releases"
echo "Make release from tag $TRAVIS_TAG: $url"
API_JSON=$(printf '{"tag_name": "%s","target_commitish": "master","name": "%s","body": "Release %s","draft": false,"prerelease": false}' "$TRAVIS_TAG" "$TRAVIS_TAG" "$TRAVIS_TAG")
echo "submitted data = $API_JSON"
response=$(curl --data "$API_JSON" --header "$GH_AUTH_HEADER" "$url")
echo "Release response: $response"
url="https://api.github.com/repos/$TRAVIS_REPO_SLUG/releases/tags/$TRAVIS_TAG"
echo "verify $url"
response=$(curl --silent --header "$GH_AUTH_HEADER" "$url")
echo "$response"
eval $(echo "$response" | grep -m 1 "id.:" | grep -w id | tr : = | tr -cd '[[:alnum:]]=')
echo "id = $id"
for filename in docs/_build/artifacts/*; do
    url="https://uploads.github.com/repos/$TRAVIS_REPO_SLUG/releases/$id/assets?name=$(basename $filename)"
    echo "Uploading $filename as release asset to $url"
    response=$(curl "$GITHUB_OAUTH_BASIC" --data-binary @"$filename" --header "$GH_AUTH_HEADER" --header "Content-Type: application/octet-stream" "$url")
    echo "Uploaded $filename: $response"
    echo $response | python -c 'import json,sys;print(json.load(sys.stdin)["browser_download_url"])' >> docs/_build/html/_downloads
done
~~~

[Doctr]: https://drdoctr.github.io
[CC]: https://github.com/goerz/cookiecutter-pypackage
[parse_version]: https://setuptools.readthedocs.io/en/latest/pkg_resources.html#parsing-utilities
[PEP 440]: https://www.python.org/dev/peps/pep-0440/
[doctr_build_sh]: https://github.com/goerz/cookiecutter-pypackage/blob/master/tests/examples/default/python_boilerplate/.travis/doctr_build.sh
[Bintray]: https://bintray.com
[Github releases]: https://help.github.com/en/github/administering-a-repository/about-releases
