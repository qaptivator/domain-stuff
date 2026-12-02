<template>
	<div class="p-4 text-xl">
		<h1>> decal to image id</h1>
		<p>
			unwrap a roblox decal/asset id into its underlying image asset id and
			rbxassetid:// uri
		</p>
		<p class="mb-8 text-sm opacity-30">
			fetches asset xml via roblox asset delivery
		</p>

		<div class="mb-4 max-w-[40rem]">
			<p class="mb-1">Asset / Decal IDs (one per line or comma-separated)</p>
			<textarea
				v-model="rawInput"
				rows="3"
				placeholder="127091803471465&#10;or paste a roblox.com/library/123... url"
				class="border p-2 w-full rounded-lg bg-slate-100 font-mono text-sm"
				@keydown.ctrl.enter="resolveAll"
			/>
		</div>

		<div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4 max-w-[40rem]">
			<div>
				<p class="mb-1">Output Format</p>
				<select
					v-model="outputFormat"
					class="border p-2 w-full rounded-lg bg-slate-100"
				>
					<option value="rbxassetid">rbxassetid://&lt;id&gt;</option>
					<option value="raw_id">Raw Image Asset ID</option>
					<option value="http_url">
						http://www.roblox.com/asset/?id=&lt;id&gt;
					</option>
					<option value="json">JSON</option>
				</select>
			</div>

			<div>
				<p class="mb-1">Optional CORS Proxy Prefix</p>
				<input
					v-model="proxyBase"
					type="text"
					placeholder="leave empty for direct, or e.g. https://.../?url="
					class="border p-2 w-full rounded-lg bg-slate-100 text-sm font-mono"
				/>
			</div>
		</div>

		<div class="mb-6 space-y-2 text-lg">
			<div class="flex flex-wrap gap-4">
				<label class="flex items-center gap-2">
					<input
						type="checkbox"
						v-model="includeSourceId"
					/>
					Show Input ID Mapping
				</label>
				<label class="flex items-center gap-2">
					<input
						type="checkbox"
						v-model="useCache"
					/>
					Cache Results (Session)
				</label>
			</div>

			<div class="flex items-center gap-4 pt-2">
				<p>Separator:</p>
				<label class="flex items-center gap-1">
					<input
						type="radio"
						value="newline"
						v-model="separator"
					/>
					Newline
				</label>
				<label class="flex items-center gap-1">
					<input
						type="radio"
						value="comma"
						v-model="separator"
					/>
					Comma
				</label>
			</div>
		</div>

		<div class="flex items-center gap-3 mb-4">
			<button
				type="button"
				:disabled="loading || parsedIds.length === 0"
				@click="resolveAll"
				class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 disabled:opacity-30 transition"
			>
				{{ loading ? 'Resolving...' : 'Resolve' }}
			</button>

			<button
				v-if="formResult"
				type="button"
				@click="copyResult"
				class="border px-4 py-2 rounded-lg bg-slate-200 hover:bg-slate-300 transition"
			>
				{{ copied ? 'Copied!' : 'Copy' }}
			</button>
		</div>

		<p
			v-if="errorStatus"
			class="my-4 text-red-500 text-base"
		>
			{{ errorStatus }}
		</p>

		<div>
			<p class="mb-1">Result</p>
			<textarea
				readonly
				v-model="formResult"
				class="border p-2 w-full max-w-[40rem] h-64 rounded-lg bg-slate-100 font-mono text-sm"
			/>
		</div>
	</div>
</template>

<script lang="ts">
import axios from 'axios'

interface ResolvedEntry {
	inputId: string
	imageId: string | null
	rbxassetid: string | null
	error?: string
}

export default {
	name: 'DecalToImageId',
	data() {
		return {
			rawInput: '',
			outputFormat: 'rbxassetid' as
				| 'rbxassetid'
				| 'raw_id'
				| 'http_url'
				| 'json',
			proxyBase: '',
			includeSourceId: false,
			useCache: true,
			separator: 'newline' as 'newline' | 'comma',
			loading: false,
			errorStatus: '',
			formResult: '',
			copied: false,
			entries: [] as ResolvedEntry[],
			cache: {} as Record<string, string>,
		}
	},
	computed: {
		parsedIds(): string[] {
			const tokens = this.rawInput
				.split(/[\s,]+/)
				.map((s) => s.trim())
				.filter(Boolean)

			const ids: string[] = []
			for (const token of tokens) {
				// Extract numeric ID from raw number or URL like .../library/123456/... or ?id=123456
				const urlIdMatch = token.match(
					/(?:\/library\/|\/store\/asset\/|[?&]id=|rbxassetid:\/\/)(\d+)/i
				)
				if (urlIdMatch) {
					ids.push(urlIdMatch[1])
				} else if (/^\d+$/.test(token)) {
					ids.push(token)
				}
			}
			return Array.from(new Set(ids))
		},
	},
	watch: {
		outputFormat() {
			this.renderOutput()
		},
		includeSourceId() {
			this.renderOutput()
		},
		separator() {
			this.renderOutput()
		},
	},
	methods: {
		buildAssetUrl(assetId: string): string {
			const target = `https://assetdelivery.roblox.com/v1/asset/?id=${encodeURIComponent(
				assetId
			)}`
			const prefix = this.proxyBase.trim()
			if (!prefix) return target
			if (prefix.endsWith('=') || prefix.endsWith('/')) {
				return `${prefix}${encodeURIComponent(target)}`
			}
			return `${prefix}${target}`
		},
		extractImageIdFromPayload(payload: string): string | null {
			try {
				const parser = new DOMParser()
				const doc = parser.parseFromString(payload, 'text/xml')
				const parserError = doc.querySelector('parsererror')

				if (!parserError) {
					const items = Array.from(doc.getElementsByTagName('Item'))
					for (const item of items) {
						if (item.getAttribute('class') === 'Decal') {
							const props = Array.from(item.children).find(
								(el) => el.tagName === 'Properties'
							)
							if (!props) continue
							for (const child of Array.from(props.children)) {
								if (child.getAttribute('name') === 'Texture') {
									const urlChild = Array.from(child.children).find(
										(el) => el.tagName.toLowerCase() === 'url'
									)
									const rawVal = (
										urlChild?.textContent ||
										child.textContent ||
										''
									).trim()
									const match = rawVal.match(/(\d+)/)
									if (match) return match[1]
								}
							}
						}
					}
				}
			} catch {
				// Fall through to regex fallback
			}

			// Fallback for non-XML or partial payloads
			const fallbackMatch = payload.match(
				/(?:asset\/\?id=|rbxassetid:\/\/)(\d+)/i
			)
			return fallbackMatch ? fallbackMatch[1] : null
		},
		async resolveSingleId(assetId: string): Promise<ResolvedEntry> {
			if (this.useCache && this.cache[assetId]) {
				const cachedId = this.cache[assetId]
				return {
					inputId: assetId,
					imageId: cachedId,
					rbxassetid: `rbxassetid://${cachedId}`,
				}
			}

			try {
				const res = await axios.get(this.buildAssetUrl(assetId), {
					responseType: 'text',
					timeout: 8000,
				})
				const body =
					typeof res.data === 'string' ? res.data : JSON.stringify(res.data)
				const imageId = this.extractImageIdFromPayload(body)

				if (!imageId) {
					return {
						inputId: assetId,
						imageId: null,
						rbxassetid: null,
						error: 'no Texture id found in payload',
					}
				}

				if (this.useCache) {
					this.cache[assetId] = imageId
				}

				return {
					inputId: assetId,
					imageId,
					rbxassetid: `rbxassetid://${imageId}`,
				}
			} catch (err: any) {
				const msg =
					err?.message === 'Network Error'
						? 'blocked by CORS or network (try a proxy prefix)'
						: err?.message || 'request failed'
				return {
					inputId: assetId,
					imageId: null,
					rbxassetid: null,
					error: msg,
				}
			}
		},
		async resolveAll() {
			this.errorStatus = ''
			this.copied = false

			if (this.parsedIds.length === 0) {
				this.errorStatus = 'enter at least one valid numeric asset/decal id'
				return
			}

			this.loading = true
			const results: ResolvedEntry[] = []

			for (const id of this.parsedIds) {
				const entry = await this.resolveSingleId(id)
				results.push(entry)
			}

			this.entries = results
			this.loading = false
			this.renderOutput()
		},
		formatEntry(entry: ResolvedEntry): string {
			if (!entry.imageId) {
				return this.includeSourceId
					? `${entry.inputId} -> ERROR (${entry.error || 'unresolved'})`
					: `ERROR (${entry.inputId}: ${entry.error || 'unresolved'})`
			}

			let formatted = entry.imageId
			if (this.outputFormat === 'rbxassetid') {
				formatted = `rbxassetid://${entry.imageId}`
			} else if (this.outputFormat === 'http_url') {
				formatted = `http://www.roblox.com/asset/?id=${entry.imageId}`
			}

			return this.includeSourceId
				? `${entry.inputId} -> ${formatted}`
				: formatted
		},
		renderOutput() {
			if (this.entries.length === 0) {
				this.formResult = ''
				return
			}

			if (this.outputFormat === 'json') {
				this.formResult = JSON.stringify(
					this.entries.map((e) => ({
						input_id: e.inputId,
						image_id: e.imageId,
						rbxassetid: e.rbxassetid,
						...(e.error ? { error: e.error } : {}),
					})),
					null,
					4
				)
				return
			}

			const sep = this.separator === 'newline' ? '\n' : ', '
			this.formResult = this.entries.map((e) => this.formatEntry(e)).join(sep)
		},
		async copyResult() {
			if (!this.formResult || !navigator?.clipboard) return
			try {
				await navigator.clipboard.writeText(this.formResult)
				this.copied = true
				setTimeout(() => {
					this.copied = false
				}, 1500)
			} catch {
				this.errorStatus = 'failed to copy to clipboard'
			}
		},
	},
}
</script>
